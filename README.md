# 🍅 Pomodoro Timer (Tkinter)

A simple **Pomodoro timer** built with **Python** and **Tkinter GUI**.  
It follows the classic Pomodoro technique:
- 25 minutes of focused work
- 5 minutes of short break
- 20 minutes of long break after every 4 work sessions  

This helps improve productivity and maintain focus.

---

## 🚀 Features
- ✅ Start, pause, and reset the timer easily.
- ✅ Automatic switching between **Work**, **Short Break**, and **Long Break**.
- ✅ Visual check marks (✔) for every completed work session.
- ✅ Simple and clean Tkinter interface.

---

## 🖼️ Demo
![Pomodoro Screenshot](tomato.png)  
*(Place your own screenshot or the `tomato.png` image here.)*

---

## 🛠️ Requirements
- **Python 3.x**
- **Tkinter** (usually comes pre-installed with Python)
- A `tomato.png` image in the same directory.

---

## 📦 Installation & Run
1. Clone this repository:
   ```bash
   git clone https://github.com/<your-username>/<repo-name>.git
   cd <repo-name>
````

2. Make sure `tomato.png` is present in the project folder.
3. Run the script:

   ```bash
   python pomodoro.py
   ```

---

## 🧩 Code Highlights

* **`start_timer()`**: Starts the countdown and alternates between work/break sessions.
* **`count_down()`**: Updates the timer text every second using `window.after()`.
* **`reset_timer()`**: Stops the timer and resets the UI.

---

## 📝 How It Works

* After every **2 reps**, you get a short break.
* After **8 reps**, you get a long break.
* Each completed work session adds a ✔ mark below the timer.

---

## 📄 Project Structure

```
pomodoro/
│
├── pomodoro.py    # Main Python script
├── tomato.png     # Image used in GUI
└── README.md      # Project documentation
```

---

## 🔧 Customization

You can change the session times inside the script:

```python
WORK_MIN = 25        # Work session duration
SHORT_BREAK_MIN = 5   # Short break duration
LONG_BREAK_MIN = 20   # Long break duration
```

---

## 📜 License

This project is open-source and available under the **MIT License**.

---

## ⭐ Contribute

Feel free to fork this repository, improve the UI, or add new features like:

* 🔔 Sound alerts when time is up
* 🌙 Dark mode
* 📊 Session statistics

```

---

### 👉 How to use it:
1. Save the above content in a file named **`README.md`** in the same GitHub repo where you push your code.
2. Update `<your-username>/<repo-name>` with your actual GitHub details.
3. Add a screenshot (optional) for a more attractive README.
```
