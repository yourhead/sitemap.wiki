
#### [SiteMap 2.07]() - July 28, 2011
 - Fixes a problem with Blog archives

#### [SiteMap 2.06]() - July 26, 2011
Fixed a problem with Lion installs
Fixed a problem where Sitemap could create large cache files.

#### [SiteMap 2.04]() - April 5, 2011
Fixed problems that could cause slow downs or crashes.



#### [SiteMap 2.03]() - Feb 26, 2011
Fixes a nasty crasher
Fixed a case where absolute URL's aren't displayed properly
Fixed an issue with the footer not being exported properly
Fixed an issue when saving a project with a ampersand (&) in filename

#### [SiteMap 2.01]() - Jan 26, 2011
Bug fixes including the dreaded 'multiple file upload' which was harmless but I got a lot of questions on
Remove Yahoo from visual ping as they are hopeless and fail constantly


#### [SiteMap 2.00]() - Nov 26, 2010

Read the entire release notes are there is a lot here!
Free for all SiteMap users!
New Name (SiteMap Plus)
10.5+ required (Leopard or Snow Leopard)
Theme support -- can improve the SiteMap look and is critical for custom columns -- Create your own custom themes by putting a file called 'xx_sm.css' in the ~application support/RapidWeaver/SiteMap directory (where xx is your theme name)
Multi File -- SiteMap can now handle xml files across multiple RW projects -- Go to settings -> SiteMap and enable "Multi RapidWeaver File SiteMaps" and then select the other projects you want to include -- you need to do this for all of your RW SiteMaps in order to get this to work.
Custom Columns. A fourth output format that let's you define 'custom columns' that go into your SiteMap -- great for 'footer' type SiteMaps
Automatic robots.txt -- you can have SiteMap automate the creation of a robots.txt file (the robots.txt simply points to your SiteMap -- if you have a custom one leave this option off to avoid overwriting it)
Insert in footer -- You can now have SiteMap automatically insert it self in the footer of pages (great for custom columns)
Visual Ping -- Now the results of a 'ping' are shown for google/bing/yahoo (yahoo fails a lot -- complain to them, not me!)
Custom Subpages -- Plugins that have custom sub pages can now be included in the SiteMap -- FaqMaker + blog do this but I'm not sure who else does (if a plugin supports it the 'show subpages' checkbox in site organization will be enabled -- selecting this shows the subpages you can include)
Keyword support -- You can now view or edit keywords in the 'site organization' view
Hide able Columns -- You can now resize,move and hide columns in the table views (Site Organization & Search Engines)_
"Search Engine" tab now shows the Full URL to each page - if it detects a problem for google indexing it will mark it red
Footer -- Now you can have both a 'header' and 'footer' text for SiteMaps
"New style" text views with more modern controls for text views
Many new columns added to 'site organization' tab
In alphabet view you can now customize how the titles look
Many of the controls have moved to setup panel

LogAlaytics
Included in the SiteMap DMG
Interested in feedback so please provide but I can't provide the same level of support as the plugin as it's still Beta
View your web stats as you view your project in a very RapidWeaver friendly manner!
Lots of intersting reports available


#### [Version 1.76]() - May 22, 2010
Sitemap now requires 10.5 (Leopard) -- If you are on 10.4 please consider upgrading (or stick with 1.74)
Nifty new manual included courtesy of Larry "Sundog".


#### [Version 1.74]() - August 25, 2009
General Snow Leopard Updates
Improved support of non-ascii characters in alphabetical view.


#### [Version 1.73]() - June 23, 2009
The "Bing" search engine is now included in the SiteMap ping feature (bringing the ping service to all three major engines: Google, Yahoo & Bing)
Sitemap pages now upload sitemap.xml by default

#### [Version 1.72]() - Feb 18, 2009
Fixed a problem where blog posts marked drafts showed up in sitemap
Added the ability to output up to 6 column output (up from the previous 2)
Archive Dates in sitemap now default to being localized to the mac localization settings



#### [Version 1.71]() - Feb 9, 2009
Fixed a problem introduced with the 1.70 'Absolute References' feature


#### [Version 1.70]() - Feb 8, 2009
Added a new option "Absolute References' for HTML Sitemap. Not normally needed or recommended but useful if you want to import the sitemap page into something else (or if you want it to be 'stand alone')
Fixed some typos and clarified some error messages.


#### [Version 1.69]() - October 6, 2008
Fixed a problem with Unicode in two column mode.

#### [Version 1.68]() - October 5, 2008

New Feature: You can now optionally turn on a two column mode for output. It works well for the most part although the 'tree' view sometimes comes out unbalanced. I've tested it on a number of configurations but if you see a problem please let support know.
Fixed a problem where hidden pages would still sometimes emit <ul> tags which can put a lot of blank space.
Cleaned up the UI a bit.
Removed the yahoo 'urllist.txt' feature -- Yahoo now uses sitemap.xml.
Removed the 'setup' button, you now get to the options like every other plugin (shift-cmd-i).
(experimental) Enabled garbage collection. Plugin should now behave nicely with the few of you who are playing with GC builds of RapidWeaver.


#### [Version 1.66]() - September 13, 2008
Added Sparkle Integration (If you have RW 4.x)
Fixed a problem where one blog was always left out of sitemap.xml
Fixed a problem where sites would publish that had 'bad' page names (e.g. page33.html) -- *NOTE* this change may cause sites that were previously publishing fine to now not since it will not catch new problems.

#### [Version 1.65u]() - August 6, 2008
“Bug Fixes”

#### [Version 1.64u]() - July 3, 2008
Fixes a problem in RW4.0 where the archive file names are not properly picked up
Version 1.63u 
June 24, 2008
Fixes an exception for blogs that have empty titles


#### [Version 1.62u]() - une 4, 2008
•	Improves export of RW Blogs (rendering speed as well as quality of render) in RW4.0

#### [Version 1.61u]() - May 29, 2008
Fixes a problem with sitemap.xml generation in RW4.0 for some people due to cruftless links. Recommended upgrade for all sitemap users.


#### [Version 1.60u]() - May 28, 2008
Recommended for RW 4.0 and RW 3.6
Fixes icon problem in RW4.0
Fixes "indexToSubstring" error in RW 4.0



#### [Version 1.58u]() - May 14, 2008
Fixes a rare error (index out of bound)
Improves performance and stability with RapidWeaver 4.0

#### [Version 1.57u]() - March 19, 2007
Fixed a problem with incorrect permalinks for RapidBlog
Added additional checks & warnings if a sitemap.xml is requested but the base URL is not properly formed (sitemap will refuse to do it if it does not begin in http:// or https://)
New Feature: You can now have sitemaps show either the 'page title' or you can have it show the 'Browser Title"


#### [Version 1.55u]() - Dec 3, 2007
Fixed a problem where not all of the built in blog categories would show up in category mode. (This only effects the standard RW blog plugin. RapidBlog always worked fine)



#### [Version 1.54u]() - Nov 29, 2007
Added a workaround for a leopard bug with table's & tokens'. In leopard you couldn't add/edit categorires. The only work around I could find was to add a seperate category editor at the bottom of the table.


#### [Version 1.53u]() - August 29, 2007
Fixed a problem with OPML export
Fixed a potential problem where Sitemap would hang up.




#### [Version 1.52u]() - August 17, 2007
Sitemap can now (optionally) put the sitemap.xml file in the 'root' directory of the web page. This is usually the desired behaviour and has long been requested so I'm REALLY glad it now does it. By default old RW3 files will load with it 'off' but you can enable it by going to settings -> sitemap and enabling the option.

Fixed a problem with RW3.6 where category sorting wasn't happening.




#### [Version 1.50u]() - July 22, 2007
You can now have multiple sitemap's each with their own visibility settings (they can not optionally now no longer share them)
Fixed a rare problem where SiteMap would occasionallly crash.



#### [Version 1.42u]() - June 19, 2007
Sitemap can now optionally include your blog posts in the sitemap.xml file (permalinks)
Sitemap now has brought back "teh snappy" It should use much less ram and in general render out large pages faster (smaller sites probably won't notice a difference)




#### [Version 1.40u]() - June 19, 2007
Fixed a HTML rendering problem in Alphabetical View
Improved Robustness: If a blog post had an invalid category (which seems to happen sometimes), Sitemap now handles it gracefully.



#### [Version 1.39u]() - June 1, 2007
SItemap will now properly show the extension on blog archives & posts if you don't use the default 'html'


#### [Version 1.38u]() - May 22, 2007
Blog Archives should now be working in both RW 3.6 and RW 3.5
Note: This version should work well in RW3.5 and RW3.6 -- Having said that the number of people to test it was somewhat limited for the obvious reason so please report any problems you see (even if they seem small)



#### [Version 1.37u]() - May 22, 2007
Fixed another RW3.6 problem -- Blog archives aren't working in 3.6 but at least they won't throw an error.
Fixed a CSS problem
Another 3.6 enhancement I can't mention :-) See below
Note: This version should work well in RW3.5 and RW3.6 -- Having said that the number of people to test it was somewhat limited for the obvious reason so please report any problems you see (even if they seem small)



#### [Version 1.36u]() - May 6, 2007
RW 3.6 compatible
Fixed a problem of double escaping ampersands.
Added additional error catching in the 'ping google' feature.
Note: This version should work well in RW3.5 and RW3.6 -- Having said that the number of people to test it was somewhat limited for the obvious reason so please report any problems you see (even if they seem small)



#### [Version 1.33u]() - March 29, 2007
Fixed a problem with RapidBlog if archives were enabled (RapidBlog doesn't support archive view in SiteMap)
Changed sitemap.xml schema to 0.9 (http://sitemaps.org/protocol.html)
New, Experimental feature: You can now 'ping' google to inform it the sitemap has changed (see setup menu->sitemap) (see here for more details on how this works)


#### [Version 1.32u]() - March 5, 2007
Fully RapidBlog compatible. Posts show up in all 3 views and are properly categorized in category view (Archive's are still not supported in RapidBlog due to differences in how archives are handled)
CSS Support. SiteMap will now assign a class based on the type of page it is. If the page type has a space (e.g. "Styled Text" then SiteMap converts the space to a dash => Styled-Text
Disable Search feature that was missing from 1.30U is back.... There is a new option for controlling of ROBOTS metatag -- You can now have the disable search either mark it as NONE or ignore it.
Blog summary text now behaves better


#### [Version 1.20u]() - September 14, 2006
Fixed a small problem for some people who occasionally had problems with the registration code not being accepted
Jumped number to '1.20' to reflect all of the new functionality added recently


#### [Version 1.14u]() - September 5, 2006
This version fixes all known problems and barring any new suprises will be released for general availability
Fixed a problem where it would occasionally pick the wrong 'file'
Fixed a problem where occasionally it would create 'phantom' archive entries
Fixed a problem for blog posts without titles throwing an error



#### [Version 1.12u]() - August 28, 2006
Now you can have Archives show even if you don't enable blog posts
Fixed a problem with how I was calculating the folder for blog posts.
Fixed a problem with blog posts with no titles
Now I only try to show Archives that actually exist.
this isn't perfect yet, in some cases RW stubbornly insists on inserting archive entries that don't exist yet. You may find that the very first archive is a 'dead' link. I'm working on it


#### [Version 1.11u]() - August 26, 2006
Fixed a few problems with 1.10u Specifically:
It was always sorting categories (even if you asked it not to)
It had some problems with blog posts that were unpublished


#### [Version 1.10u]() - August 25, 2006
Blog Posts, Blog Posts, Blog Posts... I get it, you guys want blog posts in your sitemap. See the Setup Menu to enable
You can now specify 'Ignore' words that will be ignored during sorting in Alphabet View (good to not let it sort on words like 'a','an' or 'the'


#### [Version 1.03u]() - July 19, 2006
* Improved registration detection. If you've had problems in the past with Sitemap forgetting it's registration code this version should help (please let me know if you still have problems)


#### [Version 1.02u]() - June 16, 2006
* Fixed a problem where it would error out if a non ascii chracter appeared at the very end of a description
* Fixed a problem where in tree view it would sometimes show a 'hidden' page even though you had marked 'don't show hidden pages'

#### [Version 1.0u]() - June 9, 2006
* Sitemap now no longer adds empty categories
* 1.0 release!

#### [Version 0.94u]() - May 30, 2006
* Sitemap now supports the ability to define how to sort the alphabet. Good for non-UTF8 (Ascii) languages! See the setup menu->Alphabet for details. Hint you can also use this to put numbers in alphabetical view (try 0-9)


#### [Version 0.92u]() - May 29, 2006
* Make sure you completely remove the old plugin before installing this one
* First universal binary
* New Icon

#### [Version 0.90]() - May 9, 2006
* Pages that were hidden in the menu didn't show up in Yahoo or Google sitemaps. Now fixed


#### [Version 0.89]() - May 8, 2006 -- 2 days until apple releases the ibook replacement!
* OPML output should always be properly formed. There were some problems with pages not being included and non ascii data corrupting it. It now entity escape everything properly and will pick up all the pages properly(I hope!)
* Alphabetization now properly handles non-ascii chars. It will downgrade words like Årsstämman to Arsstamman so it shows up with 'A'
* You can now optionally add a 'Legend' to the Alphabetical view (at the top). Good if you have a lot of pages to avoid scrolling (see the setup menu->Tweak Output)
* Small improvement to how pages are shown in the table view. They should now indent cleaner

#### [Version 0.88
May 3, 2006
* You can now choose if you want to sort categories by Alphabetically or you can order them however you want via drag & drop (see setup menu)



#### [Version 0.87]() - April 30, 2006
* Now supports Yahoo style urllist.txt (http://submit.search.yahoo.com/free/request)
* Fixed up some spelling mistakes
* Smalish cleanup to improve registration code entry


#### [Version 0.86]() - April 22, 2006
* OPML files now properly entity escape the description..

#### [Version 0.85]() - April 21,2006
* SiteMap now can export OPML files... Great Fun when using OmniOutliner & OmniGraffle.. See the 'Setup' tab and here for notes on how to use this
* When viewing the Sitemap in alphabetical mode SiteMap now will Alphabatize within a letter (e.g. Previously it would use the order they appeared withing a letter)
* Sitemap should now (finally) work properly in Tree mode only showing an item once regardless of what your directory structure is. If you still have problems please contact me since I think I've fixed them all now
* Internal clean up 



#### [Version 0.84]() - April 20, 2006
* Sitemap (should) now properly handles tree view with files at the root directory!
* Google Sitemaps are now properly entity escaped
* Sitemaps are now wrapped by a <div id='sitemap'> so you can add custom CSS to change the appearance (Thanks Peter Dominic Ryan for the suggestion)
* Sitemap now uses the description as the link title (Thanks Stephane Jean)
* Sitemap now properly links to offsite pages
* Sitemap now properly entity-escapes descriptions
* Sitemap now has an option for if you want to hide pages not enabled (in setup menu under 'tweaks'.... And yes I hate that but It's all I could think of so far)
* Sitemap now shows you pages that will not be shown because they are either not enabled (pages not enabled never show in site map) or because they are 'hidden' and you have set the 'Don't show pages not in sitemap' flag in the setup menu. You can tell these guys because in the site Organization Tab they will show 'hide in sitemap' and you can't change them.

