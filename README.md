# Object-Centric Sankey Diagram Visualizer (OCSD)

**OCSD Visualizer** is a web-based tool for visualizing and exploring object-centric processes using **Object-Centric Sankey Diagrams (OCSD)**.

Unlike conventional process visualizations, which typically focus on the sequence of activities or aggregate flows, OCSD provides a way to explore interactions between individual object instances, their lifecycles, and relationships across process events.

The application implements an extension of the Sankey diagram visual grammar, combining flow-based process representation with object-centric information and interactive exploration mechanisms.

**Interactive Demo:** [OCSD Visualizer](https://ilyaderezovskiy.github.io/OCSD-visualizer2/)

**Video demonstration:** [Link to the video](https://drive.google.com/file/d/1chtoysBdvb4NNYe-iLoa_QTP6W-vVXVL/view?usp=sharing )


## Key Features

- **Object-Centric Process Visualization** — represents process events as composite nodes organized into columns, with object types arranged in rows.
- **Object Lifecycle Exploration** — enables tracing individual object instances throughout the process and examining their participation in different events.
- **Object-to-Object Relationships** — supports exploration of relationships between objects participating in the same process events.
- **Interactive Object Selection** — allows users to highlight objects and their related instances across the visualization.
- **Flow Analysis** — visualizes the movement of object instances between events, with flow widths representing the number of unique objects.
- **Temporal Analysis** — provides a time-aware representation of process events and flows, allowing users to investigate process durations and temporal characteristics.
- **Coordinated Visualizations** — combines the main process diagram with additional views to support the exploration of object relationships and process characteristics.

## Visualization Approach

OCSD extends the traditional Sankey diagram paradigm to support object-centric process data.

The visualization is based on three main elements:

1. **Events** — process activities represented as columns. Each event is displayed as a composite node containing sub-nodes corresponding to the object types involved in that event.
2. **Objects** — individual object instances grouped by their types and represented within the corresponding event nodes.
3. **Flows** — connections between events representing the movement of object instances throughout the process.

This approach makes it possible to examine both the overall process structure and the behavior of individual objects.

In contrast to conventional Sankey diagrams, flow widths in OCSD represent the number of unique object instances and do not necessarily obey the flow conservation principle between consecutive events.

## Technology Stack

The application is built using the following technologies:

- **React 18** — frontend application framework.
- **JavaScript** — application logic.
- **D3.js 7** — data-driven visualization.
- **D3-Sankey** — Sankey layout and flow generation.
- **Material UI** — user interface components.
- **PapaParse** — CSV data parsing.
- **React Router** — application routing.

## Getting Started

### Prerequisites

Make sure you have the following installed:

- [Node.js](https://nodejs.org/) (with npm)
- [Git](https://git-scm.com/)

### Installation

Clone the repository:

```bash
git clone https://github.com/ilyaderezovskiy/OCSD-visualizer2.git
```

Navigate to the project directory:

```bash
cd OCSD-visualizer2
```

Install dependencies:

```bash
npm install
```

### Running the Application

Start the development server:

```bash
npm start
```

The application will be available at:

```text
http://localhost:3000
```

The development server automatically reloads the application when source files are modified.

### Building for Production

To create an optimized production build, run:

```bash
npm run build
```

The generated application will be placed in the `build/` directory.

## Project Structure

```text
OCSD-visualizer2/
├── public/                 # Static public assets
├── src/
│   ├── components/         # Reusable UI components
│   ├── pages/              # Application pages
│   ├── App.js              # Main application component
│   └── ...
├── data/                   # Process data
├── static/                 # Static resources
├── User_study/             # User study materials
├── build/                  # Production build
├── package.json            # Dependencies and scripts
└── README.md
```

## Research Context

Object-Centric Sankey Diagrams are designed to address the limitations of traditional process visualization techniques when dealing with processes involving multiple interacting object types.

In object-centric processes, a single event can involve several objects of different types, while individual objects can participate in multiple events and have interconnected lifecycles.

OCSD combines the familiar flow-based representation of Sankey diagrams with mechanisms for identifying, tracing, and investigating individual object instances and their relationships.

The visualizer serves as an implementation of this approach and provides an interactive environment for studying object-centric process structures.

## License

No license has been specified for this repository yet.

If you intend to distribute or reuse the project, consider adding an appropriate open-source license.
