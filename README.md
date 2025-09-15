# oddball-code-challenge-repo-1757937613812-test-frontend-developer

# Coding Challenge

## Problem Description
Hi Alex, this challenge is designed for the Frontend Developer position you are applying for. You will be tasked with enhancing a basic React application that uses TypeScript and modern CSS. Your goal is to implement functionality, fix bugs, and write tests.

## Requirements
1. Enhance the existing React application by implementing a new feature to filter a list of items.
2. Correct any bugs present in the starter files.
3. Write unit tests for the new feature using Jest.
4. Ensure that the application is styled using modern CSS techniques.

## Technical Specifications  
- Use React with TypeScript.
- The application should be responsive and styled using CSS/SCSS.
- The filtering feature should allow users to filter items based on a search query.
- Ensure that tests cover at least 80% of the new functionality.
- The challenge should be completable in 90 minutes.

## Starter Files

### File 1: App.tsx
```typescript
import React, { useState } from 'react';
import './App.css';
import ItemList from './ItemList';

const App: React.FC = () => {
  const [searchQuery, setSearchQuery] = useState('');
  const items = ['Apple', 'Banana', 'Cherry', 'Date', 'Elderberry'];

  const handleSearchChange = (event: React.ChangeEvent<HTMLInputElement>) => {
    setSearchQuery(event.target.value);
  };

  return (
    <div className="App">
      <h1>Item Filter</h1>
      <input 
        type="text" 
        placeholder="Search items..." 
        value={searchQuery} 
        onChange={handleSearchChange} 
      />
      <ItemList items={items} searchQuery={searchQuery} />
    </div>
  );
};

export default App;
```

### File 2: ItemList.tsx  
```typescript
import React from 'react';

interface ItemListProps {
  items: string[];
  searchQuery: string;
}

const ItemList: React.FC<ItemListProps> = ({ items, searchQuery }) => {
  const filteredItems = items.filter(item => 
    item.toLowerCase().includes(searchQuery.toLowerCase())
  );

  return (
    <ul>
      {filteredItems.map((item, index) => (
        <li key={index}>{item}</li>
      ))}
    </ul>
  );
};

export default ItemList;
```

### File 3: App.css
```css
.App {
  text-align: center;
}

input[type="text"] {
  padding: 10px;
  margin: 20px;
  border: 1px solid #ccc;
  border-radius: 4px;
}

ul {
  list-style-type: none;
}

li {
  background: #f9f9f9;
  margin: 5px;
  padding: 10px;
  border-radius: 4px;
  transition: background 0.3s;
}

li:hover {
  background: #e0e0e0;
}
```

## Sample Data 
- The sample data is embedded in the `App.tsx` file as a list of items: `['Apple', 'Banana', 'Cherry', 'Date', 'Elderberry']`.

## Evaluation Criteria
- Functionality: The filtering feature should work as intended.
- Code Quality: Code should be clean, readable, and maintainable.
- Testing: Tests should cover the filtering functionality with at least 80% coverage.
- Styling: The application should be visually appealing and responsive.

## Submission Instructions
Please submit your solution as a zip file containing the modified files. Ensure that you include:
- `App.tsx`
- `ItemList.tsx`
- `App.css`
- A test file for Jest covering your new filtering functionality. 

Make sure to follow proper coding standards and include comments where necessary. Good luck!