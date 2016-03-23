

### You will need the email you used to register the program -- All of your esellerate and loghound purchase serial numbers will be resent to you.
 
### What are the various output modes

You can output the SiteMap in three different formats:

 - “Tree" view where the SiteMap is formatted similarly to your Rapidweaver project.
 - “Alphabet" view where you arrange pages by the alphabet. The default is the English Alphabet (A-Z) but you can define your own alphabet and even re-arrange letters or group multiple letters together.
 - “Category" view. This is the most under appreciated view but perhaps the most powerful. With this view you assign each page a series of categories and the SiteMap is shown by category. This is a great way to create a custom SiteMap that only shows certain pages or shows a page twice if you are trying to steer someone to the most helpful sight (for instance your contact me page could be under 'help' as well as 'about us')

For each of the views you can select either a single or dual column mode. If you chose two column mode SiteMap will try to create balanced columns while not splitting up a view across columns (e.g. it will keep all of the category in a category view in the same colum)

Finally if you add a description to the site you can optionally turn on or off descriptions.

 
### How do I install & register SiteMap?
To install you just double click on the plugin.  To enter the registration key just enter the 'SiteMap settings' (shift-cmd-i) or view->page inspector and go to the plugin settings (the little wrench icon) and then to the registration tab -- you'll see a spot where you can copy & paste the registration code.
 
### Is there a Manual?
yes -- There is an extensive manual for SiteMap. Grab it here.

 
## Site Organization Tab

### What does 'Show Defaults that need changing' button do?
It only shows web sites where you haven't changed the default title, filename or folder name....
 
### What does "Dont allow publish if page defaults are still present"?
It will stop the publish process if you add a page but don't change the default Title, filename or foldername
 
### How do I change the default title, filename or foldername?
Easy... Type new ones in the table! (or you can go to the site inspector for that page)... They both work (although I find the table to be faster!)
 
### What is the 'Description' column and how do I enter a Description?
Easy. To enter a description simple type it in. It's used to annotate the SiteMap and it's also inserted in the meta data for that page to help search engines.
 
What is a category.. How do I use it? How do I enter it?
One of the SiteMap's you can create is by category. Let's say you have pages on fish, ducks and ponds. You may tag some things with category 'fish' and 'ponds' while others are 'ducks' and 'ponds'... Each category will show that page. To enter them just type them in per page one at a time hitting return between each one.
 



##Search Engine Tab (Google SiteMaps)

### What is SiteMap.xml and who cares?
SiteMap.xml is a file that search engines used to better index your site. It gives you the chance to specific relative importance of pages in your site as well as give hints to search engines on how often they change, etc. There is no guarantee that the search engine will actually listen to your hints but in general it seems to help provide more accurate searches.

As of April, 2007 Google, Yahoo and ask.com will read the SiteMap.xml file

For everything you ever wanted to know about SiteMaps go to http://www.SiteMaps.org

 
### Why do I get "Unsupported File Format" when I submit my SiteMap to google?
It's a little confusing since the word "SiteMap" is used in so many contexts.

First there is the plugin called "SiteMap" -- This is what you install into RapidWeaver.

This plugin generates two files. A HTML filed and a "XML" file. The "XML" file is called SiteMap.xml while the HTML file is whatever page name you give it (often index.html)

It's the "XML" file that you want to submit to google. 

 
### How do I submit my SiteMap.xml to the search engines
Each search engine has it's own particular way;

Google: http://www.google.com/webmasters
Yahoo: https://siteexplorer.search.yahoo.com/submit

however a more generic way to catch 'all' engines is to include it in the robots.txt file. Starting April 11, 2007 3 top search engines (google, yahoo, ask) will 'autodiscover' the SiteMap.xml file (http://blog.ask.com/2007/04/SiteMaps_autodi.html))

Simply put the text 

```
SiteMap: [ull url to your SiteMap]
```

Anywhere in your robots.txt file.

For instance at Loghound.com the robots.txt looks like this

```
SiteMap: http://www.loghound.com/SiteMap.xml
```


You can verify this by looking at it here http://www.loghound.com/robots.txt

For more information read this http://www.SiteMaps.org/protocol.php#informing

(Thanks to the resident SEO expert, Mark Notz, for his help in keeping up with SiteMap events)
 
### How do I tell Google or Yahoo to reindex my site?
For google you can do so here:http://www.google.com/webmasters

For Yahoo you can do so here: https://siteexplorer.search.yahoo.com

Note that starting with version 1.34U you can have SiteMap automatically 'ping' google and Yahoo by entering the full address to the SiteMap.xml into the 'SiteMap' field


 
### My SiteMap.xml file is not working... google complains!
Make sure you are placing the SiteMap.xml file in the 'root' directory. Starting with version 1.52 of SiteMap this is really easy, just enable the option and it will be automatically placed there.



Previous to 1.52 you had to do this move manually which was painful. If you still feel the need to do it manually continue reading below...

You need to make sure it's in the 'Root' directory of your site... Sadly there is no way to do this within a plugin right now so you have to either copy it over manually (yes, I know, a pain) or if you have shell access you can set up a symbolic link at the root to point to the version saved in the "files" directory under the SiteMap.

I've put together a small screencast that shows how the three different approaches work (15MB, 10 minutes). you can view the screencast here
 
### I changed my page to SiteMap.xml but it doesn't publish it!
SiteMap produces a number of files. There is the default 'user viewable' page which is a html file (for instance here). It can also (optinally) produce a 'SiteMap.xml' file. This file is uploaded with any graphics, etc. that you have to the 'files' directory under the SiteMap page (note that the 'files' directory is not always called 'files' but will always have the word 'files' in it's name)

One improtant tip that sometimes catches people. What you don't want to do is change the name of your SiteMap page to SiteMap.xml


Instead to get the SiteMap.xml file created just select the "Create 'SiteMap.xml' file for Google to Index'


 
### What are those little slider things? What does it mean to push it to the right or left?
That tells google what priority you think the pages should be. Note that this is priority within your own page, not against someone else and the priority is all relative.. If you use this feature try to be balanced (e.g. make some low and some high) otherwise it won't do anything. The way I use it is I make my main 'entry' pages high priority so google should tend to prefer those



 
### What is high priority? Left or Right?
Pushed all the way to right is highest priority. Pushed all the way to the left (all the way) will turn off priority for that site. If you want a low priority push it just a nubbin to the right (e.g. mostly, but not all the way to the left)
 
### What does 'Disable Search' do?
Simple. It removes the site from SiteMap.xml AND it puts a 'ROBOTS=NONE' in your metadata to prevent search engines from crawling that page.
 
### What does change frequency do?
It tells google how often the page changes... Again the theory is if you give it honest hints it can do a better job
 
## Other Problems

### My SiteMap is not indenting properly!
Most themes define the page CSS in a way that provides pleasant looking SiteMaps but occasionally one resets the lists. To get you started here is a snippit of code that should get your first level indenting looking right -- it's just a starting point so you will likely need to adjust it for you individual site & preferences.

```
#SiteMap ul {
padding-left:40px;
}
```

 
### What does 'set robot metadata to none' do and other options in the output settings?
There are four output options that can be a little confusing




The first one simply tells SiteMap to not include pages that you 'hide' in your sidebar menu (using the RapidWeaver page inspector) -- If you do this or not is purely a matter of choice but one implication is that selecting this option means that these pages will be excledud from your HTML SiteMap as well as SiteMap.xml. This one is hit or miss - Some like it on, some like it off.

The second option comes into play based on the disable search button under the 'search engine' tab -- When this option is on and you specifically exclude a site from your SiteMap in the search engines tab SiteMap will also insert a small snippit of code into the page itself telling any search engine who comes across this page to not index it. If you turn it off then SiteMap will not insert the extra snippit of code so if a search engine happens to stumble upon sites that you excluded from your SiteMap.xml it will stll index it. It's a little hard to explain but for most people if they go to the trouble of actually removing a page from the SiteMap.xml they (usually) don't want the page indexed so Most users probably want this on.

The third one is useful if you have more than one SiteMap page. If you have two or more pages selecting this means the SiteMap pages share settings (which pages to hide/index, etc.) Most users probably want this off.

The fourth one is to let SiteMap create 'absolute' references in the HTML page (this has no effect on the xml page for google). Normally SiteMap creates links to pages relative to itself (e.g. ../page1/page1.html) but selecting this option has SiteMap create links that are fully qualified (e.g. http://yoursite/page1/page.html) Normally you'll want to keep this off as it makes the page less portable but in some situations (such as if you import a page into another page) this can be handy. Most users probably want this off.
 
### I hid a page in the menu and now I can't unselect the 'hide in SiteMap' button
If a page is marked 'hide in SiteMap' and you can't unselect it then you probably have 'Hide Pages...' in the options tab. Unselect it if you want to hid pages in menu but allow them in SiteMap.xml

