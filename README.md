# HTTP Log Analyzer
A high-performance, hybrid desktop application for analyzing large-scale HTTP server logs. Built with a **Flask** backend and wrapped in **pywebview** for a native desktop experience. <br>The system leverages **HTMX** and **Bootstrap**, built on a Master–Detail architecture with a responsive UI and asynchronous partial page updates, delivering a seamless, desktop-like experience without full page reloads.

![Application Preview](data/preview.png)

## Key Features
* **Native Desktop Experience:** Uses `pywebview` to render the web interface within a standalone, resizable operating system window, completely abstracting the browser away from the user.
* **Large Dataset Optimization:** Implements "chunked" rendering (loading 1000 logs at a time via the `/load_more` endpoint) and an in-memory `AppState` manager to prevent DOM overload and ensure the UI remains fully responsive even with massive log files.
* **Advanced Zeek/Bro Log Parsing:** Custom-built Python engine designed to parse 27-column tab-separated network logs. It safely maps complex fields (like `orig_h`, `resp_mime_types`, `uid`) into strongly typed Python `dataclasses`.
* **Asynchronous HTMX Engine:** The application uses out-of-band swaps and dynamic partial template rendering to update log details, filter results, and load pagination without ever reloading the page.
* **Robust Error Handling:** Built-in mechanism to catch file formatting errors and intuitively display temporary error alerts directly in the UI.


## Tech Stack & Architecture

* **Core Backend:** Python 3, Flask
* **Desktop Wrapper:** Pywebview
* **Frontend:** HTML5, Jinja2, HTMX, Bootstrap 5
* **Data Structures:** Python `dataclasses`, `Enums` for configuration properties (Window sizing, Template names).


## 📂 Project Structure
```text
http-log-analyzer/
├── data/                # Sample input log files for testing
├── src/                 # Core application source code
│   ├── enums/           # Configuration properties and enumerations
│   ├── gui/    
│   │   ├── static/          # CSS and image assets
│   │   ├── templates/       # Jinja2 HTML templates and HTMX partials
│   ├── app.py           # Application entrypoint and Flask routing
│   └── log_parser.py    # Log processing and parsing logic
├── README.md            # Project documentation
└── requirements.txt     # Python dependencies
```

## Installing and running
```Bash
  ### 1.Clone the repository:
  git clone https://github.com/pawel200435/http-log-analyzer.git
  cd http-log-analyzer

  ### 2.Create a virtual environment and activate it
  uv venv
  .venv\Scripts\activate # On Windows
  source .venv/bin/activate # On macOS/Linux

  ### 3.Install required dependencies
  uv pip install -r requirements.txt

  ### 4.Launch the application
  python src/app.py

```
