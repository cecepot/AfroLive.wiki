## **Payment Methods**

* As a user, on the `/payments/add` route, I want to securely add new payment methods to my account so that I can quickly and conveniently complete my transactions without having to enter my payment details each time.

* As a user, I want to view all my saved payment options on the `/payments/options` route, so I can easily manage and choose the preferred method when making a purchase.

* As a user, I want to update my payment details on the `/payments/edit` route if my card information changes, ensuring my transactions go through smoothly without any issues.

* As a user, I want to remove outdated or unused payment methods on the `/payments/delete` route from my account, keeping my payment information organized and secure.
 ***

## **Event Listings**

* As a user, I want to be able to create(organize) a new event listing on the `/events/new` route with detailed information such as date, time, venue, and performers, so attendees can easily find and get excited about upcoming events.

* As a user, I want to browse and view detailed event listings on the `/events` route, so I can discover interesting events and make plans to attend them.

* As a user with an upcoming event, I want to update event information on the `/events/edit/:eventId` route when there are changes to the details, so attendees have the most accurate and up-to-date information.

* As a user with an upcoming event, I want to delete or cancel events on the `/events/delete/:eventId` route when necessary, so I can manage my event schedule effectively and inform potential attendees promptly.
***

## **Favorites/Bookmarks**

* As a user, I want to add events to my favorites or bookmarks on the `users/:userId/events/favorites/:eventId` route, so I can easily keep track of events I'm interested in and revisit them later.

* As a user, I want to view my list of favorite or bookmarked events on the `users/:userId/events/favorites` route, so I can quickly access information about the events I want to attend.

* As a user, I want to update my list of favorites/bookmarks by adding new events or removing old ones on the `users/:userId/events/favorites/edit` route, so my list always reflects my current interests.

* As a user, I want to remove events from my favorites/bookmarks on the `users/:userId/events/favorites/delete/:id` route if my plans change, so I can keep my list relevant and uncluttered.
***

## **Notifications**

* As a user, I want to set up notifications for upcoming events, ticket sales, and other updates on the `users/:userId/notifications/setup` route, so I never miss out on events I'm interested in and can plan accordingly.

* As a user, I want to view my notifications on the `users/:userId/notifications` route, so I can keep track of what notifications I have received and adjust my preferences as needed.

* As a user, I want to update my notification preferences on the `users/:userId/notifications/edit` route, so I receive alerts about the events and updates that matter most to me.

* As a user, I want to delete or turn off specific notifications on the `users/:userId/notifications/delete` route if they are no longer relevant, so I can control the information I receive and avoid unnecessary alerts.