# Responsive portfolio grid: my answers

## 1. Which element became the grid container?
.resource-grid becomes the grid container.

## 2. Which elements became the grid items?
.resource-card becomes the grid items.

## 3. Which rule makes the columns for wide screens?
grid-column makes the columns for wide screens.

## 4. Which rule changes the layout for a browser window of medium width?
The @media (max-width: 820px) rule handles medium-width viewports.

## 5. Which rule stops the featured card from making the phone layout too wide?
On @media (max-width: 560px), setting grid-column: auto; on .project-card.featured resets its earlier span 2 behavior so it sits naturally inside a single column instead of stretching wider than the screen.
