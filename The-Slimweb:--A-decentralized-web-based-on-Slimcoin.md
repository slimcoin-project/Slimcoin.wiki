*Note: This is a draft. The final version may differ from this document.*

***

The **Slimweb** or **Slimcoin Web2Web** is an decentralized network of documents which aims to complement the **World Wide Web** (WWW).

* **Publishers** can publish **websites** for an extremely low cost and (if they want) anonymously, and **update** them as they like.
* **Internet users** can **read websites** with a standard browser, without the need to install third-party software or having to use centralized servers, and are pointed automatically to the current version.
* The identifiers of the web sites can be used for **payments** and **donations**.

The Slimweb is based on previous work by elendirx ([Web2Web](https://github.com/elendirx/web2web)) and Graham Higgins ([ACME](https://github.com/gjhiggins/acme)) and the [WebTorrent](https://webtorrent.io) project. It is based on **semantic web** technologies. It adheres to the **KISS principle** (*keep it simple and stupid*) and is **open** for extensions. For example, it leaves the publisher the choice where to store the published documents - only if he wants he can pay a fee to a third party.

# How it works

Slimweb basically consists of documents like our well-known Web (HTML) pages. They can contain multimedia elements like images and videos as they like.

## Publishing
 
Instead of being stored on a web server, Slimweb pages are published via the BitTorrent Peer-to-Peer (P2P) network. Thanks to the WebTorrent technology, there is no need to install a BitTorrent client to read them - a simple browser with a **gateway**, a HTML/JavaScript document is enough. A page is accessible from every internet user if there is at least one copy at the BitTorrent network, and while people read the pages in their browser, they also **serve** them to other users.

A BitTorrent-only approach, however, would have the problem that only static versions of the websites can be stored, and that the existence and integrity of a particular website can only be proven if the website is online. This is why we add the **Slimcoin blockchain** as a second layer to provide an **identifier** for every site, which is a standard **Slimcoin address**.

The address can be associated with the **different versions** of the web page: 
* When the publisher publishes his page for the **first time**, he/she simply creates an **inscription transaction** that associates a **hash** of the page with the Slimcoin address. This way, the existence of the web site is stored for eternity, and thanks of the hash, nobody can tamper with the contents of the page.
* When the publisher wants to publish a **new version** of his page - for example, if he updates his blog - he first creates the new document, publishes it on BitTorrent and then creates a new inscription transaction.

All steps, the inscription transaction and the publishing on the Torrent network can be made manually or with a GUI tool, the *Slimweb Publisher*.

## Reading and accessing the Slimweb pages

How can readers now access the contents? They simply access a **Gateway** of their choice.

**Gateways** are HTML pages with a JavaScript app. Readers enter the identifier of the site they want to read and are served the newest version of the Slimweb page from the BitTorrent network. Gateways are very simple web apps that can be hosted on web servers, or even downloaded to the own computer or smartphone.

To make things easier, the Gateways consult **SPARQL Blockchain endpoints**. These are apps that translate the contents of the Slimcoin blockchain into an established machine-readable language ([RDF](https://en.wikipedia.org/wiki/Resource_Description_Framework)) and store them in a database which can be accessed and queried freely via [SPARQL](https://www.w3.org/TR/rdf-sparql-query/) (an standarized, open query language) by the Gateways. Most endpoints are hosted on Internet servers, but they can also be stored locally alongside with a Slimcoin client - for example if you want to be absolutely sure that the information has not been modified.

Important: **Only the publisher needs a Slimcoin client**. Readers can read the pages also via gateways.

# Current status and tentative roadmap

Slimweb has currently **alpha software** status. It can be already used to publish and read pages, but the structure will most likely see drastic changes.

However, we'll try to keep all apps **compatible** with current Slimweb pages. If you publish a page now with the recommended setup**, readers should be able to access it at every time in the future with an updated Gateway.

## Current limitations

* In the current version of Slimweb, **magnet links** are stored in the blockchain, containing a **torrent infohash** which becomes the identifier for the torrent file which points to the page contents. This is a simple and valid approach, but also rather limited. See below for future plans.
* The current gateways only support **one-pager websites**. These can, however, integrate other Torrent files (for images, videos or even entire sub-websites).
* New versions must all be inscribed in the Slimcoin blockchain. This has obviously scalability issues.
* There are some caveats to access the Slimweb via HTTPS. For this reason, only HTTP is currently supported.

## Future plans

### Trusty URIs

[Trusty URIs](https://www.researchgate.net/publication/259845637_Trusty_URIs_Verifiable_Immutable_and_Permanent_Digital_Artifacts_for_Linked_Data) are a way to integrate a hash of a publication into an URI. In future Slimweb versions, they will provide an alternative way to magnet links to point to documents. They are more flexible and can be used to introduce additional layers between the blockchain and the BitTorrent network, with the potential to be used for a wide range of linked-data-based applications.

### Timestamped websites

A plan exists to enhance the Slimweb to be able to update sites "off-chain" via a BitTorrent extension, to avoid the necessity of storing all versions in the blockchain. The publisher would share a document which, alongside of the infohash of the torrent file which shares his web page, contains a timestamp. The blockchain inscription would point to that document instead of pointing to the final web page. This is a bit similar to the way ZeroNet updates pages. When a reader visits such a site via a gateway, the document with the newest timestamp is displayed.

This would led to several improvements:
* Dynamic, real-time contents become possible
* No blockchain bloat as not all versions have to be inscribed. The publisher, however, can choose to inscribe all versions he likes to improve data integrity.
* Only one transaction fee per website

### Other off-chain methods

It should also be possible to update Slimweb websites via the Lightning network. However, LN has not been activated for Slimcoin yet, as a malleability fix is still lacking.

### Solid apps

[Solid](https://solid.mit.edu/) is a collection of standards created by a MIT group led by Tim Berners-Lee to create decentralized, linked-data-based social media applications. It is planned to build social media apps for Slimweb.

### Following

An idea exists to integrate a way to "follow" publications sharing them permanently with a simple button which adds it to a local WebTorrent instance in a separate browser window (so it isn't affected by the user if he surfs to other web pages in the main window) and storing it locally. This is also a bit similar to ZeroNet.

### Web mining

Slimweb page publishers could include an opt-in script to mine Slimcoin with the CPU of the visitor. This would be another way to support publication creators and similar to known approaches with Monero and (earlier) Bitcoin. There should be a standard ensuring that the script is really opt-in and does not mine without the consent of the reader.

### Payment buttons

A reader could send payments to Slimweb publishers with a payment button which points the payment to the address of the website identifier. This button would establish a connection to a Slimcoin client, so the challenge is to make it compatible with web security standards.

### Right to forget

An idea exists to give publishers the right to permanently delete websites and ressources from  Slimweb. This becomes especially important if "social apps" with personal data are realized. 

The publisher could send a special "deletion request" message to the Slimcoin blockchain, documenting his desire to make the contents associated with his Slimcoin address inaccessible. As it is not possible to delete data from the BitTorrent network (if someone shares it, it is there) the challenge would be to make access to these pages as difficult as possible:
* Gateways could negate displaying torrent hashes of "deleted" web sites. Even in the current standard configuration, if the publisher inscribed a magnet link to a torrent file with empty content, the gateway would point all readers to that empty file.
* There could be an additional blacklisting mechanism for the torrent files of accesible versions: Nodes that shared the resource after a deletion request was inscribed would be blacklisted. This would, however, probably need a more complex gateway-WebTorrent app.

There could be additional mechanisms using encryption techniques, but the described configuration would ensure that the system as such makes content inaccesible, and are comparable to data items being deleted from WWW websites like Facebook.