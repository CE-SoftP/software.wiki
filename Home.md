##  1. Wishlist Management
* Endpoint: POST /api/wishlist
* Description: Users can add items to their wishlist using this endpoint. The application checks for duplicates before adding the item, ensuring a user can save an item only once.

* Input Fields:
> **Item ID:** The unique identifier of the item to be added to the wishlist.
**Validation:**
> The application verifies that the item ID exists in the database.
> Checks if the item is already in the user's wishlist to prevent duplicates.

***

* Endpoint: GET /api/wishlist
* Description: Users can retrieve all items in their wishlist using this endpoint. The application fetches the wishlist items associated with the authenticated user.
* Response Data:

> Items List: An array of items saved in the user's wishlist, including item details such as name, description, and price.
Endpoint: DELETE /api/wishlist/

***

* Endpoint: DELETE /api/wishlist/
* Description: Users can remove an item from their wishlist using this endpoint. The application verifies ownership before deletion.
Parameters:

* Item ID: The unique identifier of the item to be removed from the wishlist.
* Validation:
* The application checks if the item exists in the user's wishlist before deletion.
