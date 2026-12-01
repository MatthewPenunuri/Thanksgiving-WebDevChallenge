1. Audience and design
The reason I made this was because I thought it would be simple and cool since nature is usually naturally interesting. The point was to make landmarks for people to be able to look at from Yosemite, also featuring the hike. In Figma I made a dark greyish background on the hero image so the text is actually readable over the bright background/sunset. One quick change I made while coding the styles.css was changing the button size so it’s way easier to tap on a phone screen without missing it.

2. Flexbox and Grid
I used Flexbox for .header-flex, .footer-flex, and .feat-grid because it lets me easily stack or spread items out in a row. I used CSS Grid for .grid since it lets the three cards sit in one column on mobile and automatically shifts into three columns on a big desktop screen without breaking anything.

3. Responsive behavior
Here’s the media query I put in my styles.css:

CSS
@media (min-width: 768px) {
.grid { grid-template-columns: repeat(3, 1fr); } (This is where grid attack paid off*)
}
At this screen size, the cards switch from a one stacked column to a three columns to fill out the page better. When I tested it at 390px wide, everything stacked nicely with zero side to side scrolling issues.

4. Accessibility
Tabbing through the page with Tab and Shift, Tab worked really smoothly, and the default focus outlines made it helped show where I was on the page. I also checked the hero text contrast against the background to make sure it’s completely readable.

5. Problem solving
A problem I had was with the card photos, they were stretching weirdly probably the source images were different sizes. I checked it in css and fixed it by adding object-fit: cover with a set height. If I had more time, I’d probably redownload the hero image or find one a better size and quality since it came out blurry.
