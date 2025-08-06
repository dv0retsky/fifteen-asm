<h2 align="center">
  🧩 15 Puzzle Game — Assembly x86 (Windows GUI)
</h2>

<div align="center">
  <img alt="Project Demo" src="./Images/readme-img.png" />
</div>

<br/>

<div align="center">

<a href="https://forthebadge.com">
  <img src="https://forthebadge.com/images/badges/built-with-love.svg" height="28">
</a>
&nbsp;
<img src="https://img.shields.io/badge/Made%20with-Assembly-blueviolet?style=for-the-badge&logoColor=white" height="28" alt="Made with Assembly">

</div>


---

## 🚀 About the Project

This project is a **Windows GUI application** of the popular **"15 puzzle"** game, written entirely in **x86 Assembly** using the **WinAPI**.  
It demonstrates advanced concepts such as:

- Direct API calls to `CreateWindowEx`, `PaintStruct`, `MessageBox`, etc.
- Handling mouse clicks and keyboard events (`WM_LBUTTONUP`, `WM_KEYDOWN`)
- Dynamic drawing using `GDI` (`RoundRect`, `DrawText`, `Brush`, `Font`)
- State management and game logic implemented at the memory level
- Randomized board with solvability logic on start

---

## 🛠 Built With

- **x86 Assembly Language**  
- **Windows API (Win32 GUI)**  
- **GDI (Graphics Device Interface)** for rendering  
- Flat memory model with `.386` directive  

---

## 🎮 Features

- Interactive tile-based logic with smooth controls  
- Keyboard navigation (arrow keys)  
- Mouse-based tile clicking  
- Dynamic tile painting and coloring  
- Confirmation dialogs for "New Game", "Exit", and "How to Play"  
- Winning condition checker + victory message  

---

## 📂 File Structure

- `Main.asm` — main application logic, game loop, UI, and WinAPI interactions  
- `AppConstants.inc` — visual and game constants (colors, tile sizes, text)  
- `WinApiConstants.inc` — constants for WinAPI calls  
- `WinApiProto.inc` — WinAPI function prototypes  

> *Note: You may need a custom macro and header file environment to build this.*

---

## ⚙️ How to Build and Run

This project requires a Windows-based assembler and linker that supports WinAPI development in Assembly. You can use:

### ✅ Recommended Toolchain

- **[MASM32 SDK](http://masm32.com/)**  
- **[GoLink](https://www.godevtool.com/)** + [GoAsm](https://www.godevtool.com/)  
- **Visual Studio (with MASM integration)**  

### 🧪 Compile Example (MASM32)

```bash
link /SUBSYSTEM:WINDOWS Main.obj
```

---

<div align="center"> Made with ❤️ by <b>dv0retsky</b> </div>