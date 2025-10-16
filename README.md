

***

# 🕵️‍♂️  Python Keylogger 🔑

Welcome to the **Simple Python Keylogger**! This lightweight tool captures keystrokes on your computer and sends periodic email reports to help learn about input monitoring and cybersecurity fundamentals.

***

## 🌟 Features

- 📝 Logs every keystroke typed on your keyboard  
- 💾 Saves logs securely in a hidden directory  
- 📧 Sends periodic email reports with captured keystrokes  
- 🛠️ Easy to configure with your Gmail and app password  
- 🛡️ For **educational and authorized use only**

***

## 🚀 How to Use

1. **Install dependencies:**  
   ```bash
   pip install pynput
   ```

2. **Configure email:**  
   Edit the bottom of `keylogger.py` file and update:  
   ```python
   EMAIL = "xxxxemail@gmail.com"  
   PASSWORD = "password"  
   INTERVAL = 300  # report interval in seconds
   ```

3. **Run the keylogger:**  
   ```bash
   python keylogger.py
   ```

4. **Check logs:**  
   Logs are saved at:  
   - Windows: `%APPDATA%\.keylogs\keylog.txt`  
   - Linux/Mac: `~/.keylogs/keylog.txt`

5. **Receive reports:**  
   Email report will be sent every interval with logged keystrokes!

***

## ⚠️ Important Notes

- Use only on machines you have permission to test on!  
- Use a Gmail **App Password** with 2FA enabled for email functionality.  
- Stop keylogger anytime by pressing `Ctrl+C` in the terminal.  
- This tool is for **educational purposes only.**  
- Respect user privacy and laws!

***

## 💡 Why?

This project helps you understand:  
- Keyboard input capturing with Python  
- Writing logs to files  
- Working with threads and timers  
- Sending automated emails with Python's `smtplib`

***

## 🤝 Contributing

Feel free to contribute improvements, bug fixes, or add new features. Pull requests and issues are welcome!

***



## 👨‍💻 About the Author

Somnath Sing Patar  
BTech Cybersecurity Student  
Government College of Engineering and Leather Technology  
[GitHub Profile](https://github.com/Somnath-2024-40)

***
