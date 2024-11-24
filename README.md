# Lesson 05: Variable in JavaScript

## Table of Contents

1. [Introduction of HTML + CSS + JavaScript](#introduction-of-html--css--javascript)
2. [HTML (HyperText Markup Language)](#html-hypertext-markup-language)
   - [Key Concepts](#key-concepts)
3. [CSS (Cascading Style Sheets)](#css-cascading-style-sheets)
   - [Key Concepts](#key-concepts-1)
4. [JavaScript (JS)](#javascript-js)
   - [Key Concepts](#key-concepts-2)
5. [Putting It All Together](#putting-it-all-together)
6. [Review](#review)
7. [Install Vanilla + JavaScript + Vite](#install-vanilla--javascript--vite)
8. [Install Tailwindcss and Prettier](#install-tailwindcss-and-prettier)
9. [Run the Json Server](#run-the-json-server)
10. [Variables Name Restrictions](#variables-name-restrictions)
11. [Practice on Variables](#practice-on-variables)
12. [Naming Conventions](#naming-conventions)
    - [camelCase](#camelcase)
    - [PascalCase](#pascalcase)
    - [kebab-case](#kebab-case)
    - [snake_case](#snake_case)
13. [Conclusion](#conclusion)

### Introduction of Variable in JavaScript

In JavaScript, variables are fundamental building blocks that allow you to store and manipulate data. A variable is essentially a named container that holds a value, which can be a number, string, object, or any other data type. Variables enable you to label data with a descriptive name, making your code more readable and maintainable.

### HTML (HyperText Markup Language)

HTML is the backbone of any web page. It's a markup language that tells the web browser how to structure the web page. HTML uses tags to mark up text, images, and other content to display it on the web page.

### Key Concepts

- **Tags**: The building blocks of HTML. Examples include `<p>` for paragraphs, `<h1>` to `<h6>` for headings, `<img>` for images, and `<a>` for links.
- **Attributes**: Provide additional information about elements. For example, the `src` attribute of the `<img>` tag specifies the path to the image you want to display.
- **Structure**: A typical HTML document has a structured format with a `<!DOCTYPE html>` declaration, followed by `<html>`, `<head>`, and `<body>` sections.

## CSS (Cascading Style Sheets)

CSS is used to style and layout web pages. It allows you to add colors, fonts, spacing, and positioning to your HTML elements, making your web pages visually appealing.

#### Key Concepts:

1. **Declaration**: You declare a variable using one of the three keywords: `var`, `let`, or `const`.
   - `var`: Declares a variable that is function-scoped or globally scoped if declared outside a function. It can be re-assigned and re-declared.
   - `let`: Declares a block-scoped variable, which can be re-assigned but not re-declared within the same scope.
   - `const`: Declares a block-scoped variable that cannot be re-assigned or re-declared. The value must be assigned at the time of declaration.

2. **Initialization**: You can initialize a variable with a value at the time of declaration. If not initialized, the variable will have the value `undefined`.

3. **Usage**: Once declared, you can use the variable in your code by referring to it by name.

## JavaScript (JS)

JavaScript is a programming language that enables interactive web pages. It's what makes web pages dynamic, allowing for user interaction, data manipulation, and much more.

### Key Concepts

- **Variables**: Containers for storing data values. JavaScript has `var`, `let`, and `const` to declare variables.
- **Functions**: Blocks of code designed to perform a particular task. A function is executed when "something" invokes it (calls it).
- **Events**: Actions that can be detected by your web application. For example, the `click` event occurs when a user clicks on something.

## Putting It All Together

When combined, HTML, CSS, and JavaScript allow for the creation of complex, interactive, and beautiful web pages. HTML provides the structure, CSS adds styling, and JavaScript brings interactivity. By mastering these three, you'll be well on your way to becoming a proficient web developer.

## Review

1. Reviewed basics of HTML and CSS
2. Set up VSCode for Code Editor
3. Load JavaScript inside the HTML file such <script>, onclick=""
4. How to use comments
5. use console.log to send message to the Browser

## Install Vanilla + JavaScript + Vite

1. type: npm create vite@latest
2. name of your project
3. select the framework as React you want to develope the project
4. select the language of programming
5. change directory to the created directory of your project
6. run: npm i or npm install
7. npm run dev to start your project

## Install Tailwindcss and Prettier

npm install -D tailwindcss
npm init -y
npm i -D prettier-plugin-tailwindcss
npx tailwindcss init

@tailwind base;
@tailwind components;
@tailwind utilities;

npx tailwindcss -i ./src/input.css -o ./src/css/index.css
npx tailwindcss -i ./src/input.css -o ./src/style.css --watch
"prettier": "npx prettier --write \*_/_.html"

## Run the Json Server

type: npx json-server -w data/products.json -p 3500

## Variables Name Restrictions

[] 1. We can't use special words, Example: let
[] 2. We can't start with a number
[] 3. We can't use special characters. except any variables that must begin with a letter, underscore (\_), or dollar sign ($)

## Practice on Variables

1. click Show Quantity: 0 // Output: 0
2. click Add to Cart // Output: 1
3. click Add to Cart // Output: 2
4. click +2 // Output: 4
5. click +3 // Output: 7
6. click Reset Cart // Output: 0

## Naming Conventions

### camelCase

- **Definition**: In [`camelCase`], the first letter of the identifier is lowercase, and the first letter of each subsequent concatenated word is capitalized.
- **Usage in JavaScript**: Commonly used for naming variables, functions, and instances. It is the conventional case style for most of JavaScript.
- **Example**: `let myVariableName = "value";`

### PascalCase

- **Definition**: In [`PascalCase`], the first letter of each concatenated word is capitalized, including the first word.
- **Usage in JavaScript**: Primarily used for naming classes, interfaces, enums, and sometimes namespaces or modules. It signifies that the identifier represents a type or a constructor function.
- **Example**: `class MyClass {}`

### kebab-case

`kebab-case` is a naming convention where words are lowercase and separated by hyphens (`-`). It is often used in filenames, CSS class names, and URLs because it is easy to read and URLs are case-insensitive.

### snake_case

## Conclusion

Both [`camelCase`] and [`PascalCase`] are widely used in JavaScript, each in contexts that help improve readability and indicate the purpose or usage of the identifier. Choosing the appropriate case style is crucial for writing clean, understandable, and maintainable code. In summary, while `kebab-case` is useful and widely used in various aspects of web development, it is not suitable for naming JavaScript identifiers due to the language's syntax rules.


