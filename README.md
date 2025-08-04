# Mensajes Iglesia

Mensajes Iglesia is a desktop application built with Python and Tkinter that allows users to send WhatsApp messages to groups using contact data stored in Excel. It’s designed for churches or community groups that want a simple tool for managing mass communication.

![App Icon](Boundless.png)

## 🛠 Features

- Send WhatsApp messages to multiple contacts directly from an Excel file.
- Built with a simple, intuitive GUI using Tkinter.
- Uses Twilio API to connect to WhatsApp.
- Drag-and-drop Excel file loading.
- Message preview before sending.

## 📦 Requirements

- Python 3.8+
- Tkinter
- `pandas`
- `openpyxl`
- `twilio`

Install everything using:

```bash
pip install -r requirements.txt
```

## 🚀 How to Run

```bash
python gui_iglesia.py
```

## 📁 Excel Format

Ensure your Excel file (e.g., `contactos_iglesia.xlsx`) has a column labeled:

```
Name        | Phone
------------|------------
Juan Pérez  | +1234567890
```

## 📸 Screenshot (optional)
You can add a screenshot of the interface here if you want.

## 📝 License

This project is for **demonstration and educational purposes only**. Not intended for public redistribution.

## 👤 Author

- **Oscar Mochizaki**  
  [LinkedIn](https://www.linkedin.com/in/oscar-mochizaki20)  
  [GitHub](https://github.com/omochizaki)
