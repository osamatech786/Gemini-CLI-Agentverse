# Shadowblade Profile Website

This project creates a personal profile website for a hero codenamed 'Shadowblade'. The design features a dark, futuristic theme with electric blue accents, utilizing a two-column layout built with CSS Flexbox.

## Project Context

This project was developed as part of a Gemini CLI hands-on course: **Agentverse**.
You can find more information about the course here: [https://codelabs.developers.google.com/agentverse-developer/instructions](https://codelabs.developers.google.com/agentverse-developer/instructions)

## Features

*   **Dark, Futuristic Theme:** A sleek, dark aesthetic with vibrant electric blue highlights.
*   **Responsive Layout:** Uses CSS Flexbox for an adaptable two-column design.
*   **Profile Section:** Dedicated area for hero's codename, profile picture, and a brief bio.
*   **Detailed Information:** Sections for 'About', 'Skills & Abilities', and 'Contact'.
*   **Clean Code:** Well-commented `index.html` and `styles.css` files.

## Setup and Usage

To view this website locally:

1.  **Clone the repository** (if you haven't already).
2.  **Navigate to the project directory** in your terminal.
3.  **Start a local web server.** You can use Python's built-in HTTP server:
    ```bash
    python -m http.server 8000
    ```
4.  **Open your web browser** and go to `http://localhost:8000`.

## Customization

*   **Profile Picture:** Replace `img/my_img.jpeg` with your desired image.
*   **Content:** Edit `index.html` to change text, skills, and contact information.
*   **Styling:** Modify `styles.css` to adjust colors, fonts, and layout.

## Prompts Used

This project was created and modified using the following prompts in the Gemini CLI:

1.  **Initial Website Creation:**
    ```
    In the current folder, create a personal profile website for a hero codenamed 'Shadowblade'. The design must be a dark, futuristic theme with electric blue accents. All code must be in separate index.html and styles.css files. The layout must use CSS Flexbox for a two-column design. All generated code must be clean, well-commented, and professional. Make sure you have a place holder spot for profile picture.
    ```

2.  **Starting the Python Web Server:**
    ```
    Use Python's built-in web server to start the Shadowblade Profile website you just created.
    ```

3.  **Creating Coding Guidelines:**
    ```bash
    cat << 'EOF' > GEMINI.md
      ### **Coding Guidelines**
      **1. Python Best Practices:**

      *   **Type Hinting:** All function and method signatures should include type hints for arguments and return values.
      *   **Docstrings:** Every module, class, and function should have a docstring explaining its purpose, arguments, and return value, following a consistent format like reStructuredText or 
      Google Style.
      *   **Linter & Formatter:** Use a linter like `ruff` or `pylint` and a code formatter like `black` to enforce a consistent style and catch potential errors.
      *   **Imports:** Organize imports into three groups: standard library, third-party libraries, and local application imports. Sort them alphabetically within each group.
      *   **Naming Conventions:**
          *   `snake_case` for variables, functions, and methods.
          *   `PascalCase` for classes.
          *   `UPPER_SNAKE_CASE` for constants.
      *   **Dependency Management:** All Python dependencies must be listed in a `requirements.txt` file.

      **2. Web APIs (FastAPI):**

      *   **Data Validation:** Use `pydantic` models for request and response data validation.
      *   **Dependency Injection:** Utilize FastAPI's dependency injection system for managing resources like database connections.
      *   **Error Handling:** Implement centralized error handling using middleware or exception handlers.
      *   **Asynchronous Code:** Use `async` and `await` for I/O-bound operations to improve performance.
    EOF
    cat GEMINI.md
    ```
