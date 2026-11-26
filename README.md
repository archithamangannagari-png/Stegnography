# Image Steganography Using C

## Project Overview
This project implements image steganography using the C programming language. It hides secret text data inside a BMP image using the Least Significant Bit (LSB) technique.

## Features
- Encode secret text into a BMP image.
- Decode hidden text from a stego image.
- Preserve the original image format.
- Use LSB-based data hiding.

## Technologies Used
- C Programming
- File Handling
- Bitwise Operations
- BMP Image Processing
- Linux

## How It Works

### Encoding
1. Read the source BMP image.
2. Read the secret text file.
3. Hide the secret data in the image using LSB encoding.
4. Generate the output stego image.

### Decoding
1. Read the stego image.
2. Extract the hidden data using LSB decoding.
3. Display or save the recovered secret data.

## Compilation

```bash
gcc *.c -o steganography
```

## Execution

Encoding and decoding commands depend on your project's command-line argument format. Update these examples to match your implementation.

## Author
**Architha Mangannagari**

B.Tech – Electronics and Communication Engineering
