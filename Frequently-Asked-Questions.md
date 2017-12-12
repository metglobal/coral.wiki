* ### How can I use Coral API?
You need Coral credentials in order for you to benefit from it. Responsible BDM of yours will assist to let you obtain.

* ### Are P1 and P2 platform hotels the same?
No, these two platforms use completely different databases. Cosmos which is new product database is designated for Coral.

* ### I cannot access the API from Iran, Iraq, Lebanon.. What can I do?
We have an exclusive URL for the countries Google ban. For the live env, it is https:/api-proxy.hotelspro.com/api/v2 and for the test one, it is https:/api-test-proxy.hotelspro.com/api/v2

* ### How can you perform crossmatch? What do you need from us?
We do need a file including your hotel codes, provider IDs that you work with (such: HotelBeds, GTA, Expedia, etc…) and then we will match our Hotel Codes with Provider IDs.

* ### I am getting “please go to provision first!” error. What should I do?
You might get these error because of 2 reason. One of them can be that you try to send booking request after 10 min of provision call. On the other hand, you are jumping over the Provision step and directly going to Booking.

* ### I have lots of expired products at the Provision. Why?
* ### How can I use search method via POST method?
Just change your GET method to POST. You will be able to send up to 1000 hotels in a single request. Don’t forget you have to add your hotels in the body section.

* ### How many properties in your inventory?
We currently have 450K+ products in our inventory.

* ### Why am I getting cheapest prices at the Search step?
In regard to our new endpoint, you will be getting cheapest prices at the Search stage. The next step called Hotel Availability will provide you all available rooms of selected hotel.

* ### What is Cosmos? Do I need separate credentials for it, too?
Cosmos is our Product Database and has an API system as Coral does. You need separate credentials to access it.

* ### Coral generates different booking codes. Does it affect my bookings?
No, confirmation codes are for hotels. Hotels will recognise these codes for accommodation.

* ### How can I access my bookings via API? Does interface display my bookings?
There is no interface for the test env. You need to call bookings endpoint. api/v2/bookings/<book_code or provision_code>

* ### Am I able to show policies at the Search Step?
Yes, we can enable this setting on our backoffice.



