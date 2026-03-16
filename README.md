# RP2040 Dual-Channel DMA ADC Acquisition

High-performance analog data acquisition using DMA for the Raspberry Pi Pico (RP2040).

## Features

- **Dual-channel sampling**: External voltage (ADC0/GPIO26) and internal temperature sensor
- **100 kSps aggregate sample rate** (50 kSps per channel)
- **DMA-based acquisition**: Zero CPU overhead during sampling
- **Ping-pong buffering**: Continuous acquisition without data loss
- **Ring buffer architecture**: 1000 samples per channel with automatic wraparound
- **Real-time statistics**: Running averages and voltage/temperature conversion

## Hardware Connections

```
ADC0 (GPIO26) - Connect your analog input (0-3.3V)
                Internal temperature sensor automatically configured
```

## Architecture

### DMA Double Buffering
The system uses two DMA buffers (A and B) in a ping-pong configuration:
1. DMA fills Buffer A while CPU processes Buffer B
2. When Buffer A is full, interrupt fires
3. DMA switches to Buffer B while CPU processes Buffer A
4. Repeat indefinitely

### Ring Buffers
Each channel has a 1000-sample ring buffer:
- Automatically overwrites oldest data when full
- Lock-free access for single producer/consumer
- Maintains write index, read index, and count

### ADC Round-Robin
The ADC automatically sequences through channels:
- Sample ADC0 → Sample ADC4 → Sample ADC0 → ...
- Hardware-controlled sequencing ensures consistent timing
- Results stored interleaved in DMA buffer

## Sample Rate Calculation

```
ADC Clock: 48 MHz
Target Rate: 100 kSps (total)
Channels: 2

Clock Divider = 48 MHz / 100 kHz = 480
Per-channel rate = 100 kHz / 2 = 50 kHz
```

The ADC clock divider is set to achieve approximately 100k total conversions per second.

## Memory Layout

```
DMA Buffer A [512 samples]  ←→  DMA Channel  ←→  ADC FIFO
DMA Buffer B [512 samples]      (alternating)     ↑
                                                   |
                                            [Round-robin]
                                             CH0  CH4
     ↓ (interrupt handler)
     
Process & Distribute:
  Sample[0] → ADC0 Ring Buffer [1000 samples]
  Sample[1] → Temp Ring Buffer [1000 samples]
  Sample[2] → ADC0 Ring Buffer
  Sample[3] → Temp Ring Buffer
  ...
```

## Building

### Prerequisites
- Pico SDK installed and `PICO_SDK_PATH` environment variable set
- CMake 3.13 or later
- ARM GCC toolchain

### Build Steps

```bash
mkdir build
cd build
cmake ..
make
```

This produces `adc_dma_dual.uf2`

### Flashing

1. Hold BOOTSEL button while connecting Pico to USB
2. Copy `adc_dma_dual.uf2` to the RPI-RP2 drive
3. Pico will automatically reboot and run the program

## Usage

### Viewing Output

Connect to the Pico's USB serial port at 115200 baud:

```bash
# Linux/Mac
screen /dev/ttyACM0 115200

# Windows (use PuTTY or similar)
# Connect to appropriate COM port
```

### Expected Output

```
=== RP2040 Dual-Channel DMA ADC ===
Sample Rate: 50000 Hz per channel
Ring Buffer Size: 1000 samples
DMA Buffer Size: 512 samples

Starting acquisition...

=== ADC Statistics ===
ADC0 Ring Buffer: 1000 / 1000 samples
Temp Ring Buffer: 1000 / 1000 samples
Latest ADC0: 2048 (1.650 V)
Latest Temp: 1891 (24.3 °C)
=====================

100-sample averages:
  ADC0: 2051.3 counts (1.652 V)
  Temp: 1888.7 counts (24.4 °C)
```

## API Usage

### Reading Samples

```c
// Check if data available
if (!ring_buffer_empty(&adc0_ring)) {
    uint16_t raw_value = ring_buffer_get(&adc0_ring);
    float voltage = adc_to_voltage(raw_value);
    printf("ADC0: %.3f V\n", voltage);
}

// Temperature reading
if (!ring_buffer_empty(&temp_ring)) {
    uint16_t raw_temp = ring_buffer_get(&temp_ring);
    float temperature = adc_to_temperature(raw_temp);
    printf("Temperature: %.1f °C\n", temperature);
}
```

### Accessing Latest Sample (without removing)

```c
// Peek at most recent sample
uint32_t latest_idx = (adc0_ring.write_idx - 1 + RING_BUFFER_SIZE) % RING_BUFFER_SIZE;
uint16_t latest_value = adc0_ring.buffer[latest_idx];
```

### Computing Statistics

```c
// Calculate average over last N samples
float avg = calculate_average_adc0(100);  // Last 100 samples

// Find min/max
uint16_t min = 4095, max = 0;
for (uint32_t i = 0; i < adc0_ring.count; i++) {
    uint32_t idx = (adc0_ring.read_idx + i) % RING_BUFFER_SIZE;
    uint16_t val = adc0_ring.buffer[idx];
    if (val < min) min = val;
    if (val > max) max = val;
}
```

## Configuration Options

Edit the defines at the top of `adc_dma_dual.c`:

```c
#define SAMPLE_RATE_HZ      100000   // Target sample rate
#define RING_BUFFER_SIZE    1000     // Samples per channel
#define DMA_BUFFER_SIZE     512      // DMA transfer size
```

### Changing Sample Rate

To modify the sample rate, adjust `SAMPLE_RATE_HZ` and the clock divider will be recalculated. Note:
- Maximum reliable rate: ~500 kSps (total across all channels)
- Minimum divider: 96 (based on ADC conversion time)

### Adding More Channels

To sample additional channels:

1. Increase `NUM_CHANNELS`
2. Add channels to round-robin mask:
   ```c
   adc_set_round_robin((1 << 0) | (1 << 1) | (1 << 4));  // ADC0, ADC1, ADC4
   ```
3. Create additional ring buffers
4. Update `process_dma_buffer()` to distribute samples

## Troubleshooting

### No data appearing in ring buffers
- Check ADC clock divider (may be too fast)
- Verify DMA channel is starting: `dma_channel_start(dma_chan)`
- Ensure ADC is in free-running mode: `adc_run(true)`

### Incorrect sample rate
- Measure actual rate with oscilloscope on ADC input
- Adjust clock divider in `init_adc()`
- Account for conversion time (~96 cycles minimum)

### Ring buffers overflowing
- Increase `RING_BUFFER_SIZE`
- Process data more frequently in main loop
- Consider reducing sample rate

### Temperature readings seem wrong
- Temperature sensor has ±2°C accuracy
- Readings affected by die temperature
- May need calibration offset

## Performance Notes

- **CPU Usage**: <1% during acquisition (all handled by DMA)
- **Latency**: Maximum ~5.12 ms (512 samples ÷ 100 kHz)
- **Memory**: ~7 KB for buffers (2×1000 + 2×512 samples × 2 bytes)
- **Maximum Rate**: Limited by ADC (500 kSps total) and FIFO depth

## Advanced Applications

### Signal Processing
```c
// Apply moving average filter
float filtered = 0;
for (int i = 0; i < FILTER_TAPS; i++) {
    uint32_t idx = (adc0_ring.write_idx - 1 - i + RING_BUFFER_SIZE) % RING_BUFFER_SIZE;
    filtered += adc0_ring.buffer[idx] * filter_coefficients[i];
}
```

### Triggering
```c
// Trigger on threshold crossing
static bool triggered = false;
uint16_t current = adc0_ring.buffer[adc0_ring.write_idx - 1];
if (!triggered && current > THRESHOLD) {
    triggered = true;
    // Capture data
}
```

### Data Logging
```c
// Write to SD card or stream via USB
for (uint32_t i = 0; i < adc0_ring.count; i++) {
    uint32_t idx = (adc0_ring.read_idx + i) % RING_BUFFER_SIZE;
    fprintf(logfile, "%u,%u\n", timestamp++, adc0_ring.buffer[idx]);
}
```

## License

This code is provided as-is for educational and commercial use.

## References

- [RP2040 Datasheet](https://datasheets.raspberrypi.com/rp2040/rp2040-datasheet.pdf)
- [Pico SDK Documentation](https://raspberrypi.github.io/pico-sdk-doxygen/)
- Chapter 4.9: ADC and Temperature Sensor (RP2040 Datasheet)
- Chapter 2.5: DMA (RP2040 Datasheet)
