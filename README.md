# Web Development Practical Questions with Tips & Tricks

## 1. HTML – 10 Questions  

1. Create a webpage with a heading, paragraph, and image.  
   > **Tip:** Use semantic tags like `<section>` and `<article>` to organize your content meaningfully.  
2. Add a table with headers and 3 rows of data.  
   > **Trick:** Use `<thead>`, `<tbody>`, and `<tfoot>` to structure tables for better accessibility.  
3. Create a form with `input`, `textarea`, `checkbox`, and `radio` buttons.  
   > **Tip:** Use the `name` attribute carefully for grouping radio buttons.  
4. Link another HTML page using an anchor (`<a>`) tag.  
   > **Trick:** Use relative paths for linking local files and absolute URLs for external sites.  
5. Embed a YouTube video using `<iframe>`.  
   > **Tip:** Use `allowfullscreen` attribute to enable full-screen mode on embedded videos.  
6. Create a nested list (ordered inside unordered).  
   > **Trick:** Nested lists are great for showing hierarchy or sub-items—practice styling them with CSS.  
7. Use semantic tags: `<header>`, `<nav>`, `<main>`, `<footer>`.  
   > **Tip:** These tags improve SEO and accessibility by defining the page structure clearly.  
8. Add metadata in the `<head>` section (title, description).  
   > **Trick:** Use descriptive meta tags for better search engine ranking and social media previews.  
9. Create an image gallery using multiple `<img>` tags.  
   > **Tip:** Use `alt` attributes meaningfully for accessibility and SEO.  
10. Use the `<label>` tag with inputs for accessibility.  
    > **Tip:** Linking `<label>` with `for` attribute improves form usability and screen reader support.

---

## 2. CSS – 10 Questions  

11. Style a paragraph with custom font, color, and line height.  
    > **Tip:** Use `line-height` to improve readability.  
12. Create a styled navigation bar using Flexbox.  
    > **Trick:** Use `justify-content: space-between` to distribute nav items evenly.  
13. Add hover effects to buttons and links.  
    > **Tip:** Use `transition` for smooth hover animations.  
14. Build a styled table with borders, padding, and alternate row colors.  
    > **Trick:** Use `nth-child(even)` for zebra-striping rows easily.  
15. Use Google Fonts in your webpage.  
    > **Tip:** Select fonts that pair well together (e.g., one serif + one sans-serif).  
16. Create a responsive layout using media queries.  
    > **Tip:** Start mobile-first by designing for small screens first, then add breakpoints.  
17. Use `position: absolute`, `relative`, and `fixed` in different elements.  
    > **Trick:** Understand stacking context and z-index when using positioned elements.  
18. Animate an element on hover using `transition`.  
    > **Tip:** Use `ease-in-out` timing for natural animation flow.  
19. Build a layout using CSS Grid with 2 rows and 3 columns.  
    > **Tip:** Use `grid-template-areas` for readable grid layouts.  
20. Create a circular profile image using `border-radius`.  
    > **Trick:** Use `border-radius: 50%` on a square image to make a perfect circle.

---

## 3. CSS Project – 10 Questions  

21. Build a personal portfolio landing page.  
    > **Tip:** Keep your design clean and focus on your best work.  
22. Create a product card with image, title, price, and button.  
    > **Trick:** Use box shadows and subtle hover effects for a modern look.  
23. Design a responsive pricing section with 3 columns.  
    > **Tip:** Highlight the “most popular” option with a different background or border.  
24. Clone the layout of a simple website (e.g., YouTube header).  
    > **Tip:** Use browser dev tools to inspect styles and replicate them.  
25. Create a contact form with styled inputs and submit button.  
    > **Trick:** Use focus styles for inputs to improve UX.  
26. Build a responsive two-column layout using Flexbox.  
    > **Tip:** Use `flex-wrap` to stack columns on smaller screens.  
27. Style a blog article layout with side navigation.  
    > **Trick:** Keep the sidebar sticky for easy access while scrolling.  
28. Make a responsive image gallery with hover effects.  
    > **Tip:** Use CSS Grid combined with `gap` for spacing.  
29. Create a footer with social media icons and links.  
    > **Trick:** Use icon fonts like Font Awesome or SVG icons for scalability.  
30. Design a “404 Not Found” page with creative CSS styling.  
    > **Tip:** Add humor or creative visuals to improve user experience on error pages.

---

## 4. JavaScript Basics – 10 Questions  

31. Create a JS function that alerts “Hello World”.  
    > **Tip:** Practice writing reusable functions with parameters.  
32. Ask for user's name using `prompt()` and greet them.  
    > **Trick:** Always validate user input to avoid empty or invalid data.  
33. Create a calculator with add, subtract, multiply, divide.  
    > **Tip:** Use `parseFloat()` to correctly handle decimal inputs.  
34. Write a function to check if a number is even or odd.  
    > **Trick:** Use the modulus operator `%` efficiently.  
35. Take a number input and print its square.  
    > **Tip:** Use `Math.pow()` or the `**` operator for exponentiation.  
36. Use `if`, `else if`, and `else` to check age categories.  
    > **Tip:** Order your conditions from most specific to general.  
37. Create a temperature converter (C ↔ F).  
    > **Trick:** Test with edge cases like freezing and boiling points.  
38. Generate a random number between 1 and 100.  
    > **Tip:** Use `Math.floor(Math.random() * 100) + 1`.  
39. Use `confirm()` to ask user permission.  
    > **Trick:** Use the returned boolean value to control program flow.  
40. Build a simple quiz with 3 questions and score display.  
    > **Tip:** Store questions and answers in arrays or objects for scalability.

---

## 5. JS Operators, Prompt, Arithmetic – 10 Questions  

41. Use prompt to take 2 numbers and perform arithmetic operations.  
    > **Tip:** Always convert prompt input from string to number before calculation.  
42. Build a tip calculator using user inputs.  
    > **Trick:** Use template literals to display results neatly.  
43. Ask the user their birth year and calculate age.  
    > **Tip:** Consider the current date for precise age calculation.  
44. Take two numbers and show which is larger using `if-else`.  
    > **Tip:** Use the ternary operator for concise code.  
45. Create a BMI calculator.  
    > **Trick:** Validate inputs to avoid divide-by-zero errors.  
46. Calculate area of circle from user-given radius.  
    > **Tip:** Use `Math.PI` constant for precision.  
47. Take marks of 5 subjects and calculate average & grade.  
    > **Tip:** Use arrays to store marks and loop to calculate sum.  
48. Use `prompt` to take temperature and give weather message.  
    > **Trick:** Use `switch` or `if-else` for multiple conditions.  
49. Create a simple interest calculator.  
    > **Tip:** Use comments to explain the formula.  
50. Take a number and print multiplication table up to 10.  
    > **Tip:** Use loops for dynamic table generation.

---

## 6. JS DataTypes, Loops, Arrays, DOM – 10 Questions  

51. Create an array of 5 fruits and loop through it.  
    > **Tip:** Use `forEach()` for cleaner iteration.  
52. Add and remove items from an array.  
    > **Trick:** Use `push()`, `pop()`, `shift()`, and `unshift()`.  
53. Create an object with properties: name, age, hobby.  
    > **Tip:** Practice accessing and updating object properties dynamically.  
54. Write a function to reverse a string.  
    > **Trick:** Convert string to array with `split()`, reverse, then join back.  
55. Loop from 1 to 50 and print only even numbers.  
    > **Tip:** Increment loop counter by 2 for efficiency.  
56. Build a simple to-do list in console (add, remove, list items).  
    > **Tip:** Use arrays to manage your tasks, practice CRUD operations.  
57. Change the text of an element using `getElementById`.  
    > **Tip:** Use `textContent` vs `innerHTML` appropriately.  
58. Create a button that changes the background color of a div.  
    > **Trick:** Use event listeners instead of inline `onclick`.  
59. Build a counter with “+” and “−” buttons using DOM.  
    > **Tip:** Disable decrement button when count is zero to avoid negatives.  
60. Make a form that displays the submitted input below it (live preview).  
    > **Trick:** Use `input` or `keyup` event for instant updates.

---

Happy coding! 🚀  
Practice these questions, and remember — building small projects while experimenting with these tips will boost your confidence and skill fast!
