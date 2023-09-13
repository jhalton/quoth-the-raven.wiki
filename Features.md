# MVP Features

## Books
* **C** -The admin should be able to create new books to add to the store. Once created, this book should be available for view in the book detail page as well as any and all related collections

* **R** -All users-- logged in consumer, not logged in consumer, and admin should be able to view all books, including information about price.

* **U** -The admin should be able to edit information on existing books. These changes should reflect immediately when the book is viewed on its detail page as well as all related collections.

* **D** -The admin should be able to delete books. Deleting a book should remove it from all related collections.


## Collections
* **C** -The admin should be able to create a collection of books. This collection should dynamically render in the book detail page based on the collection the book my be related to. 

* **R** -All users should be able to see collections on the landing page and the book detail page. 

* **U** -The admin should be able to edit what items exist in a collection. <br>
        -The logged in consumer should be able to add items to their wishlist. 

* **D** -The admin should be able to delete items from a collection without deleting an item entirely from the app. <br>
        -The logged in consumer should be able to remove items from their wishlist, whether by deleting from the list or (stretch) by adding it to their cart 


# Stretch Goals

## Reviews
* **C** -The logged in consumer can create reviews. They can choose to declare whether their review includes spoilers. <br>
        -If the consumer is not logged in, they cannot create a review. Instead, there will be a link to log in or sign up to leave a review. <br>
        -The admin cannot leave a review.

* **R** -All users can read reviews. These will be displayed at the bottom of the book detail page with a star rating and the review. They will appear in order of newest to oldest.

* **U** -A logged in consumer can update their own reviews. 

* **D** -A logged in consumer can delete their review. <br>
        -The admin can delete reviews. <br>
        -A consumer who is not logged in cannot delete reviews.

## Cart
* **C** -The consumer (both logged in and not) should be able to add items to their cart. <br>
        -The admin does not have a cart available to add to.

* **R** -The consumer should be able to see the items they add to their cart with an image of the book, the quantity they are ordering, the price (or subtotal if order multiple copies), and the current total for their cart. At the bottom of the cart you should see the option to checkout.

* **U** -The consumer should be able to update the quantity of items in their cart as they are shopping.

* **D** -The consumer should be able to delete items from their cart, and even empty their entire cart if they so choose.