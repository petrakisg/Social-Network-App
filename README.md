# Social Network App (Graph Algorithms)

![Python](https://img.shields.io/badge/Python-3.x-blue.svg)
![C++](https://img.shields.io/badge/Language-C++-00599C.svg)
![wxPython](https://img.shields.io/badge/GUI-wxPython-orange.svg)

> **Academic Context**: This project was developed as an assignment for the **"Data Structures"** course (5th Semester, Fall 2024) at the Department of Informatics and Telecommunications (Dit-Uoi), University of Ioannina.

This repository contains a Social Network Analysis application that demonstrates graph theory concepts. It features a Python backend/GUI and a C++ implementation for computationally intensive graph algorithms.

---

## 📖 About the Project

This application visualizes and analyzes social network graphs through multiple interfaces and technologies:

- **Dual GUI Options**: Choose between a `PyQt5`-based interface (`Social Network.py`) or a `wxPython`-based GUI (`social_network_wx.py`) for interactive graph construction and visualization.
- **Graph Visualization**: Real-time network visualization using `pyvis` for interactive HTML-based graph rendering and `networkx` for structural analysis.
- **Native C++ Backend**: A high-performance C++ implementation (`social_network.cpp`) of core graph algorithms (shortest path, mutual friends) for computationally intensive operations.
- **Network Operations**: Add/remove users, create/delete connections, visualize the graph, and run algorithmic analysis on the network.

---

## 📂 Repository Structure

```text
Social-Network-App/
├── Social Network.py                   # Main Python application (PyQt5-based)
├── social_network_wx.py                # Graphical User Interface built with wxPython
├── social_network.cpp                  # C++ implementation of graph algorithms
├── requirements.txt                    # Python dependencies (PyQt5, pyvis, faker, etc.)
└── requirements_wx.txt                 # wxPython specific dependencies
```

## 📄 File Descriptions

| File | Description |
| :--- | :--- |
| **`Social Network.py`** | The main Python script that acts as the entry point for the application. It handles the core logic, data structures for the social graph, and user interactions via a PyQt5 GUI. |
| **`social_network_wx.py`** | A Graphical User Interface (GUI) implementation using `wxPython`, providing a visual way to construct the network, add friends, and visualize connections. |
| **`social_network.cpp`** | Native C++ source code implementing core graph algorithms (e.g., shortest path, mutual friends) for high-performance execution. |
| **`requirements.txt`** | Dependency file listing the required pip packages (like `pyvis`, `faker`, `PyQt5`, `networkx`) needed to run the main application. |
| **`requirements_wx.txt`** | Dependency file for the wxPython GUI variant (`wxPython`, `pyvis`, `Faker`, `networkx`). |

---

## ⚙️ Setup & Execution

1. **Install Dependencies**: 
   Ensure you have Python 3.x installed, then install the dependencies via pip:
   ```bash
   # For the main PyQt5 version:
   pip install -r requirements.txt

   # For the wxPython GUI version:
   pip install -r requirements_wx.txt
   ```
2. **Run the Application**:
   Launch the main Python script from your terminal:
   ```bash
   python "Social Network.py"
   ```
   Or, if you want to use the wxPython GUI version:
   ```bash
   python social_network_wx.py
   ```

---

## 👨‍💻 Author

This project was developed at the **Department of Informatics and Telecommunications, University of Ioannina (Arta, Greece)**.

- **George Petrakis** (petrakisgeorge@icloud.com)

---

## 📜 License

This project is licensed under the [MIT License](LICENSE).

*University of Ioannina - Department of Informatics and Telecommunications (Arta, Greece)*