# Cards-Material-UI

A small React page that shows a grid of six portfolio cards built with Material-UI components.

## Features

- Responsive grid of cards, each with an image, title and description
- Card content defined in one array and rendered through a reusable component

## Built with

- React (Create React App)
- Material-UI

## Project structure

- `src/App.js`: page heading and card grid
- `src/components/Card.js`: card data and grid layout
- `src/components/SingleCard.js`: a single card
- `src/Images/`: card images

## Getting started

```bash
npm install
npm start
```

The development server uses http://localhost:3000 by default. `npm run build` creates a production build in `build/`.

## Status and limitations

- Learning project from 2020, written to practise Material-UI. It uses older library versions and may need an older Node.js release.
- The text is placeholder content, and the Share and Learn More buttons have no action.
