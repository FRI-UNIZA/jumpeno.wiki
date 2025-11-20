# Code style
This document describes the code style rules agreed upon the team. The goal is to maintain readable and consistent code across the entire project. 
## Brackets
We use the **Allman (BSD) brace style** throughout the project.
In this style, the opening brace of a block is placed on a new line below the line that triggers the block, rather than being attached to it.
The same rule applies to the closing brace, which also appears on its own separate line.<br><br>
`if (condition)`<br>
`{`<br>
    `code1;`<br>
`}`<br>
`else`<br>
`{`<br>
    `code2;`<br>
`}`<br>
## Constants
When defining constants inside classes, enums, or static classes, we use **SCREAMING_SNAKE_CASE.**<br>
This format uses uppercase letters with underscores between words.

## Section separators
In order to keep code clear and easy to navigate, we use section separators. These consist of comment + 140 ‘-’ signs.<br><br>
`// Comment --------------------------------------------------------------------------------------------------------------------------------------------`
<br><br>
Every component or utility file should use the following structure:<br>
•	Constants<br>
•	Parameters<br>
•	Attributes<br>
•	Markup (to compute  CSSClass and styles)<br>
•	Lifecycle (constructor and component life cycles)<br>
•	Methods / Actions (all remaining methods that can be separated by own names)<br><br>
Using #region blocks is also acceptable if it improves readability in the IDE.

## CSS comments
We also apply section separators in CSS files to keep styles consistent and easy to navigate, mostly for:<br>

•	Variables<br>
•	Styles<br>
•	Nested Styles
(e.g., Styles > Header, Styles > GameOptions)<br>
•	States / Variants as NoLoader (state) or Danger (Variant)<br>

CSS selector division:
Every CSS selector should follow the same property order.
The required order is:
1.	Position (position, left, right, top, bottom, z-index)
2.	Display (flex and grid properties)
3.	Size (width, height, margin, padding and everything related to box model)
4.	Style (background, color, border, outline)
5.	Content (content and font properties)
6.	Transform
7.	Animations (animation, transition)
8.	Actions
(everything related to input actions )

