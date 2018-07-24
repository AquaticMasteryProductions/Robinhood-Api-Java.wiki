<a name='home'></a>
If you were wondering what goes on under the hood of a RobinhoodApi instance, here ya go.

- [Multi/Two-Factor Authentication Login](#MFA)
- [ApiMethods, RequestManager, & Unirest](#HTTP)
- [Pagination & Paginated Iteration](#PAGE)

<a name='MFA'></a>
## Multifactor Authentication
Robinhood users are able to use Multi-factor (also called Two-factor) authentication to protect their accounts. This is a great, and rather standard, feature -- but it makes Api logging in a little more challenging. As of RobinhoodApi v0.8.4 (*unreleased*, [see this commit](https://github.com/AquaticMasteryProductions/Robinhood-Api-Java/commit/f0d87bdfee5312cee3aa007b93fb601bf298380a)), we are now able to login with accounts that use multi-factor logins.

If you're familiar with the RobinhoodApi, you might be used to logging in like this:
```java
RobinhoodApi api = new RobinhoodApi("email", "password");
//or this
RobinhoodApi api = new RobinhoodApi();
api.login("email", "password");
```
This works great; it's nice and concise. It does not, however, work with multif-factor authentication (henceforth referred to as MFA). If the account is known to not use MFA, the above methods will be fine, but if it isn't already known those methods may fail. To get around this, we must first check whether the user has MFA enabled:
```java
//Make an API instance
RobinhoodApi api = new RobinhoodApi();
//Request information about authentication requirments
AuthorizationData authData = api.loadAuthData("email","password");
//Check if the user has MFA enabled
if (authData.requiresMfa()) {
	System.out.println("This account requires MFA");
}
```
If the returned ``authData`` does not requires MFA, it will already hold an token and the instance will automatically login. If MFA *is* required, the user will need to input the generated authentication code in order to complete the login (either from a third party app like Authy, or through sms text). Here is an example using JOptionPane:
```java
//Make an API instance
RobinhoodApi api = new RobinhoodApi();
//Request information about authentication requirments
AuthorizationData authData = api.loadAuthData("email","password");
//Check if the user has MFA enabled
if (authData != null && authData.requiresMfa()) {
	String code = JOptionPane.showInputDialog("Code:");
	LoginStatus status = api.loginMfa("email", "password", code);
	status.println();
}
```
This will (...or at least *should*) prompt the user to input a MFA code, then use that code to complete the login process. You may notice that MFA is a lot less clean than non-MFA login; you even have to check for ``null``, ew.
<a name='HTTP'></a>
## Communicating with Robinhood through REST

<a name='PAGE'></a>
## Pagination & Paginated Iteration
When requesting lists of data from Robinhood -- anything that extends the ``ApiElementList`` class -- then the response will likely be *paginated*. You can think of this as if you were scrolling through a webstore or a book, you can be on page 3, with the ability to go back to page 2 or forwards to page 4. Robinhood paginated responses look like this:
```json
{
    "previous": null,
    "results": [{
        "splits" : "https://api.robinhood.com/instruments/42e07e3a-ca7a-4abc-8c23-de49cb657c62/splits/",
        "quote" : "https://api.robinhood.com/quotes/SBPH/",
        "symbol" : "SBPH",
        "bloomberg_unique" : "EQ0000000028928752",
        "tradeable" : true,
        "market" : "https://api.robinhood.com/markets/XNAS/",
        "name" : "Spring Bank Pharmaceuticals, Inc. Common Stock"
    },
    ...
    ],
    "next": "https://api.robinhood.com/instruments/?cursor=cD04NjUz"
}
```
You can see the response gives us three (3) bits of information: "previous", "results", and "next". You're a very smart person, I'm sure you can figure that out on your own.

*"But what does this mean for programming with these responses? I want all the results not just 1/5 of them!"*

Well, have we got the solution for you: ***Paginated Iteration***. The ``Paginated Iterator`` takes in an ``ApiElementList`` (and a ``Configuration`` for account data) will automatically make a request to Robinhood for the next page when the last response has been exhausted. That was a lot of jargon, let's use an example to show how the iterator can be used:
```java
/* This will load all of the Instruments tracked by Robinhood into a normal ArrayList for ease of use */

//Get the request manager instance
RequestManager rm = RequestManager.getInstance();
//Make a new API instance
RobinhoodApi api = new RobinhoodApi();

//Get the paginated list of all instruments (stocks, etc) tracked by Robinhood
InstrumentList list = rm.makeApiRequest(GetAllInstruments.getDefault());

//Build a PaginatedIterator with the InstrumentElementList we just got from Robinhood
PaginatedIterator<Instrument> iterator = new PaginatedIterator<>(list);
//Instantiate the normal ArrayList to store all the values (preventing anymore pagination)
ArrayList<Instrument> purelist = new ArrayList<>();

//Loop though the paginated iterator and add each value to pureList
while (iterator.hasNext()) {
    purelist.add(iterator.next());  
}  
purelist.forEach( instrument -> System.out.println(instrument.getName()));
```
We would show the results... but there are thousands of lines so.. just trust us?

Now, that was pretty cool (at least we think so), but iterators are so much hassle to work with, you need the ``hasNext()`` and the ``next()`` and the blah blah. Java has the ``Iterable`` interface for a reason! To make things easier and more consise, the API wrapper has a very neat method called ``buildIterable`` that will return what we like to call a PaginatedIterable -- yes, it's a very unique name. This method essentially wraps a ``PaginatedIterator`` in an ``Iterable`` for ease of use (like ``forEach`` lamdas and whatnot). The API instance will also add it's ``Configuration`` to the ``Iterable``, allowing for iteration over private account details as well. Here is an example of how to use it:
```java
/* This will load all of the Instruments tracked by Robinhood into a normal ArrayList for ease of use */
//Make a new API instance
RobinhoodApi api = new RobinhoodApi();

//Get the request manager instance
RequestManager rm = RequestManager.getInstance();

//Get the paginated list of all instruments (stocks, etc) tracked by Robinhood
InstrumentList list = rm.makeApiRequest(GetAllInstruments.getDefault());

//Instantiate the normal ArrayList to store all the values (preventing anymore pagination)
ArrayList<Instrument> purelist = new ArrayList<>();

//Build a PaginatedIterable with the InstrumentList we just got from Robinhood
//Loop though the paginated iterator and add each value to pureList
api.buildIterable(list).forEach( element -> purelist.add(iterator.next() );
  
purelist.forEach( instrument -> System.out.println(instrument.getName()));
```

We recommend using these Paginated Iteration tools to load all the needed data into a conventional data structure (List, Map, Queue if you're daring); this is because of the time it takes for the iterator to make new requests each time it's current data runs out. It also makes it possible to get specific indexed results instead of looking through a whole list. In coming developments, the Paginated iteration will likely be used behind the scenes, making the API simpler to use, but we (we meaning [Jono](https://github.com/JonoAugustine) who made it) were just way too excited about it not to share!