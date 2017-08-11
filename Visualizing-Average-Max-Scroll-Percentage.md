Nebula provides Google Analytics data so that the calculated metric of "Avg. Max Scroll Percentage" can be created. A custom report can be created to show the Page, Unique Pageviews, and Avg. Max Scroll Percentage, and after clicking into a page it shows the device category along with its respective Unique Pageviews and Avg. Max Scroll Percentage as well. Within that will show data on the actual browser size.

These metrics are great for determining how far are users scrolling on various pages on their device. For example,  the average max scroll percentage for the homepage on desktop may be 28%.

But what if we want to actually see what elements the average user is actually seeing? How far is 28% in reality? Well Nebula can now give an approximate visualization!

All you need to do is add `?scroll_max=28` to the URL of any page and Nebula will add a red line to that location and gradient fill beneath it based on approximately what the user may have been able to see. Change the number 28 to be whatever the Google Analytics report shows (and this does support decimals). Be sure to resize your browser window to match the browser size reported in Google Analytics to best represent the visualization!

This also works on your phone or various viewport sizes. Again, since all environments are slightly different this is only a close approximation, but can help inform decisions for making improvements.