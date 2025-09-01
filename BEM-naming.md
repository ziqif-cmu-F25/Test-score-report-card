BEM (Block, Element, Modifier) is a popular naming convention and methodology for writing CSS classes, aiming to organize and maintain front-end code, especially in large and complex projects.
Key Components of BEM:
Block:
A standalone, independent entity that is meaningful on its own. It represents a distinct component of the user interface.
Example: header, button, card, menu.
Element:
A part of a block that has no standalone meaning and is semantically tied to its block. Elements are dependent on their parent block.
Naming Convention: block-name**element-name (uses two underscores).
Example: card**title, menu**item, button**icon.
Modifier:
A flag on a block or element used to change its appearance or behavior based on state, size, or theme.
Naming Convention: block-name--modifier-name or block-name**element-name--modifier-name (uses two hyphens).
Example: button--primary, card--disabled, menu**item--active.
