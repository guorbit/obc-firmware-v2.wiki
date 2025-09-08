This page documents how to use the SPI flash functions implemented in `flash.h` and `flash.cpp`.

---

## Initialization

Before using the flash memory, initialise the SPI interface and chip:

```cpp
#include "flash.h"

void setup() {
Serial.begin(115200);
flashInit();
}
```
---

## Writing Data

Use `flashWrite(addr, data, len)` to write data to the chip.

- `addr`: 24-bit address (0x000000 → 0xFFFFFF)
- `data`: pointer to a buffer containing the data
- `len`: number of bytes to write

Example:

```cpp
const uint8_t data[5] = { 'H', 'E', 'L', 'L', 'O' };
flashWrite(0x000000, data, 5);
```

This writes HELLO starting at address 0x000000.

---

## Reading Data

Use `flashRead(addr, buffer, len)` to read from the chip.

- `addr`: 24-bit address
- `buffer`: pointer to a buffer where data will be stored
- `len`: number of bytes to read

Example:

```cpp
uint8_t buffer[5];
flashRead(0x000000, buffer, 5);

Serial.print("Read buffer: ");
for (int i = 0; i < 5; i++) {
    Serial.print((char)buffer[i]);
}
Serial.println();
```

Expected output:

```arduino
Read buffer: HELLO
```

---

## Dumping flash

Two helper functions are available:

- `flashDumpAll()` → prints the entire 16 MB contents over serial
- `flashDumpPartial(startAddr, length)` → prints a specific range

Example:

```cpp
flashDumpPartial(0x000000, 64); // Dump first 64 bytes
```