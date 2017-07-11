There are tons of different ways to report on page load time, but Nebula provides a way to measure the median time of the site overall (individual pages can be reported this way as well).

Navigate to the **User Timings** report under Behavior > Site Speed > User Timings

Find the timing category called `Performance Timing`, then click on the timing variable named `Window Load`. This will show the times for the full load from navigation start to window load. You may use the other variables such as "Server Response" to report on only the server-side (PHP generation time), for example.

Note that the `Avg. User Timing (sec)` column heading total is likely much higher than reality! This is an average value, so each individual value will affect the whole. For example, a user whose page is stuck and doesn't load for 100 seconds will bring up the average even if there are 50 entries and all others load at 1 second (the average in this hypothetical would be **2.98 seconds** when the actual median would be 1 second).

To avoid this, apply a Secondary Dimension of `Hit ID` to the report. Make sure you are sorted by the `Avg. User Timing (sec)`. Then divide the total User Timing Sample number by 2. In the case above, the 100 total divided by 2 would be 50. Now, find the 50th row and look at the Avg. User Timing (sec) column. Since this is a single point of data (and not an average) **this is the median value**!

In a real-world example of 84 user timings, the overall average was **5.33 seconds**, but the median was **2.64 seconds**.

**Tip: Use segments in Google Analytics to see how page load time changes with different cohorts!**