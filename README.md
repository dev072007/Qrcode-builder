# QR Code Generator in Python

A simple Python project that generates a QR code from any URL or text entered by the user and saves it as a PNG image.

## Features

- Generate QR codes from URLs or text
- Save the QR code as a `.png` image
- Automatically adds the `.png` extension if not provided
- Simple command-line interface
- Beginner-friendly project

## Technologies Used

- Python 3
- qrcode
- Pillow

## Installation

1. Clone this repository:

```bash
git clone https://github.com/your-username/qr-code-generator.git
```

2. Navigate to the project folder:

```bash
cd qr-code-generator
```

3. Install the required libraries:

```bash
pip install qrcode[pil]
```

## Usage

Run the program:

```bash
python main.py
```

Example:

```
Enter your URL: https://github.com
Filename you want to save it as: github
```

Output:

```
github.png
```

The generated QR code image will be saved in the project folder.

## Project Structure

```
qr-code-generator/
│── main.py
│── README.md
```

## Example Code

```python
import qrcode

url = input("Enter your URL: ")
filename = input("Filename you want to save it as: ")

if not filename.endswith(".png"):
    filename += ".png"

img = qrcode.make(url)
img.save(filename)

print("QR Code generated successfully!")
```

## Future Improvements

- Add custom QR code colors
- Add custom image/logo inside the QR code
- Create a GUI using Tkinter
- Generate QR codes in different formats
- Add error handling for invalid input

## Author

**Dev Kumar**

B.Tech Computer Science Student | Learning Python & Data Science

---

⭐ If you found this project helpful, consider giving it a star on GitHub!
