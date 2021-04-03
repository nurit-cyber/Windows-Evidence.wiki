# Web Browser Forensics Introduction

Windows and most web browser store information about searches and search habits in forms of cache and cookies. These can be saved locally to the machine and the web browser to quickly load web pages and to store search history. 

Accessing this information reveals search habits to the investigator and what searches have been performed on the local system. 

To simplify the searches, the tool being used for web history is BrowsingHistoryView by Nirsoft, a free tool available to search and organize web searches. 

# Importance

Web browsing history reveals a lot about an individual, especially about intent. Incredibly useful information can be revealed depending if the suspect researched before hand how to deploy a malware on a system and later there was a malware attack in the business.

In the purpose of child pornography and human trafficking, similar evidence can arise. If an individual consistently tries to frequent to websites that have child pornography or searches for human trafficking resources, there is a level of intent shown by the web searches.  

# Evidence

## Chrome

In Google Chrome, searches are traditionally stored under Users\[user]\AppData\Local\Google\Chrome\User Data\Default\. BrowsingHistoryView, however, parses all of the information for the user. 

After specifying which search engine to look into, BrowsingHistoryView displays only Chrome searches on the machine. 

![image](https://user-images.githubusercontent.com/54545478/113492075-544f5f00-94a3-11eb-8c15-9268296732f8.png)

In Google Chrome, searches for the kittens were found along with the Firefox search to download the browser along with "how to not be sketchy". 

These searches have been broken down into separate "Visit Types". Most are listed as "Links", which are general searches that are typed in the search bar and then redirected to the search results of the terms. 

"Typed URL"s are URLs that BrowsingHistoryView deems that was physically typed in by the user to access a specific site. It differs what is considered a "Typed URL" by browser (e.g. Firefox's "Typed URL" is different from Chrome's "Typed URL").

However, the private search performed by Chrome, "how to avoid pizza", is no where to be found. 

## Edge/IE

![image](https://user-images.githubusercontent.com/54545478/113492115-85c82a80-94a3-11eb-9616-d82663e08394.png)

## Firefox

![image](https://user-images.githubusercontent.com/54545478/113492038-22d69380-94a3-11eb-81a9-03e3e5e3d9d0.png)

## Tor

Tor is a search engine that was created with privacy in mind. This creates some difficulties in finding what was searched using Tor, as not Tor does not store any files related to the user's search, such as cache and cookies. 

Looking into Tor's folders yielded no results either, most of the files were directly related to how Tor ran on the system. 

# Analysis

All of the web searches were found and displayed in BrowsingHistoryView except for Tor, which is a search engine designed around privacy, and the private browsing windows designed for each of the other browsers. 

This means that the searches performed in private windows are not stored locally, which was double checked in the temp folders created for the browsers on the Windows machine. 

# Implications