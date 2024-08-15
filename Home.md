Welcome to the **Guestara Menu Management API** Postman Collection. This collection contains all the necessary API endpoints for managing categories, subcategories, and items within a menu structure. Each endpoint allows you to perform CRUD (Create, Read, Update, Delete) operations on categories, subcategories, and items, along with search functionality for items by name.

The API is built using Node.js, Express.js, TypeScript, Prisma ORM, and PostgreSQL.

## **Collection Structure**

The collection is divided into the following folders:

1. **Categories**
    
    - Contains all endpoints related to managing categories.
        
    - Create, retrieve and update categories.
        
    - Retrieve categories by ID or name.
        
    - Fetch all categories at once.
        
2. **Subcategories**
    
    - Contains all endpoints related to managing subcategories.
        
    - Create, retrieve and update subcategories.
        
    - Retrieve subcategories by ID or name.
        
    - Fetch all subcategories or those under a specific category.
        
3. **Items**
    
    - Contains all endpoints related to managing items.
        
    - Create, retrieve and update items.
        
    - Retrieve items by ID or name.
        
    - Fetch all items, items under a category, or items under a subcategory.
        
4. **Search**
    
    - Contains an endpoint for searching items by name.
        
    - Search is flexible and allows partial name matching.