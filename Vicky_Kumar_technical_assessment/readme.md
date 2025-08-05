# VectorShift Frontend Technical Assessment

A modern, scalable pipeline builder application built with React and FastAPI, featuring a flexible node abstraction system and beautiful UI.

## 🚀 Features

### Part 1: Node Abstraction
- **BaseNode Class**: A flexible abstraction that follows SOLID principles
- **Factory Pattern**: Easy creation of new node types
- **Template Method Pattern**: Consistent node structure with customizable hooks
- **5 New Node Types**: Filter, Transform, Condition, Math, and Data nodes

### Part 2: Modern Styling
- **Clean Design**: Modern, professional UI with consistent styling
- **Responsive Layout**: Works well on different screen sizes
- **Interactive Elements**: Hover effects and smooth transitions
- **Color-coded Nodes**: Each node type has a distinct color for easy identification

### Part 3: Enhanced Text Node
- **Dynamic Sizing**: Node height adjusts based on content
- **Variable Detection**: Automatically detects `{{variables}}` in text
- **Dynamic Handles**: Creates input handles for each detected variable
- **Real-time Updates**: Handles update as you type

### Part 4: Backend Integration
- **DAG Detection**: Checks if pipeline is a valid Directed Acyclic Graph
- **Pipeline Analysis**: Counts nodes and edges
- **User-friendly Alerts**: Clear feedback on pipeline validation
- **CORS Support**: Proper cross-origin request handling

## 🏗️ Architecture

### SOLID Principles Implementation

1. **Single Responsibility Principle (SRP)**
   - Each node class has a single responsibility
   - BaseNode handles rendering structure
   - NodeFactory handles node creation

2. **Open/Closed Principle (OCP)**
   - BaseNode is open for extension, closed for modification
   - New node types can be added without changing existing code

3. **Liskov Substitution Principle (LSP)**
   - All node types can be substituted for BaseNode
   - Consistent interface across all nodes

4. **Interface Segregation Principle (ISP)**
   - Node interfaces are specific to their needs
   - No forced dependencies on unused methods

5. **Dependency Inversion Principle (DIP)**
   - High-level modules don't depend on low-level modules
   - Both depend on abstractions

### Folder Structure
```
frontend/
├── src/
│   ├── components/
│   │   └── nodes/
│   │       ├── BaseNode.js          # Base abstraction
│   │       ├── NodeFactory.js       # Factory pattern
│   │       ├── NodeRenderer.js      # Node rendering
│   │       ├── InputNode.js         # Input node
│   │       ├── OutputNode.js        # Output node
│   │       ├── LLMNode.js           # LLM node
│   │       ├── TextNode.js          # Enhanced text node
│   │       ├── FilterNode.js        # New: Filter node
│   │       ├── TransformNode.js     # New: Transform node
│   │       ├── ConditionNode.js     # New: Condition node
│   │       ├── MathNode.js          # New: Math node
│   │       └── DataNode.js          # New: Data node
│   ├── App.js                       # Main app component
│   ├── ui.js                        # Pipeline UI
│   ├── toolbar.js                   # Node toolbar
│   ├── submit.js                    # Submit functionality
│   ├── store.js                     # State management
│   └── index.css                    # Global styles
backend/
├── main.py                          # FastAPI backend
└── requirements.txt                 # Python dependencies
```

## 🛠️ Installation & Setup

### Backend Setup

1. Navigate to the backend directory:
   ```bash
   cd backend
   ```

2. Install Python dependencies:
   ```bash
   pip install -r requirements.txt
   ```

3. Start the backend server:
   ```bash
   uvicorn main:app --reload
   ```

The backend will be available at `http://localhost:8000`

### Frontend Setup

1. Navigate to the frontend directory:
   ```bash
   cd frontend
   ```

2. Install Node.js dependencies:
   ```bash
   npm install
   ```

3. Start the frontend development server:
   ```bash
   npm start
   ```

The frontend will be available at `http://localhost:3000`

## 🎯 Usage

1. **Create a Pipeline**: Drag nodes from the toolbar onto the canvas
2. **Connect Nodes**: Click and drag from output handles to input handles
3. **Configure Nodes**: Click on nodes to configure their properties
4. **Text Variables**: Use `{{variable_name}}` in text nodes to create dynamic inputs
5. **Analyze Pipeline**: Click "Analyze Pipeline" to validate your DAG

## 🔧 Node Types

### Core Nodes
- **Input**: Data input with configurable name and type
- **Output**: Data output with configurable name and type
- **LLM**: Large Language Model with system and prompt inputs
- **Text**: Enhanced text processing with variable detection

### New Nodes (Demonstrating Abstraction)
- **Filter**: Filters data based on conditions
- **Transform**: Transforms data (uppercase, lowercase, etc.)
- **Condition**: Conditional branching (true/false outputs)
- **Math**: Mathematical operations on two inputs
- **Data**: Static data source with configurable type

## 🎨 Design Features

- **Modern UI**: Clean, professional design with consistent spacing
- **Color Coding**: Each node type has a distinct color
- **Interactive Feedback**: Hover effects and smooth transitions
- **Responsive Layout**: Works on different screen sizes
- **Accessibility**: Proper contrast and readable fonts

## 🔍 Backend API

### POST /pipelines/parse
Analyzes a pipeline and returns:
```json
{
  "num_nodes": 5,
  "num_edges": 4,
  "is_dag": true
}
```

## 🧪 Testing

The application includes:
- Error handling for invalid node types
- Graceful fallbacks for rendering errors
- Input validation on the backend
- CORS configuration for cross-origin requests

## 🚀 Future Enhancements

The abstraction system makes it easy to add:
- New node types
- Custom styling themes
- Advanced validation rules
- Node templates
- Import/export functionality

## 📝 License

This project is part of the VectorShift technical assessment.
