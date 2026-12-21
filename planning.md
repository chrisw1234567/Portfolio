The purpose of my website is to share things I'm interested in while also giving some insight into my life and what brought me here. (but mainly the cool stuff I want to share)
The audience I want to reach would be people interested in the same things as I am :)

The data I want to display is related to data centers and global warming, currently my plan is to use average monthly temperatures (https://ourworldindata.org/grapher/average-monthly-surface-temperature) and the share of electricity demand used by data centers (https://ourworldindata.org/grapher/data-centers-share-electricity-demand?tab=table&time=2025) I hope they can visualize the effect that data centers have on our world.
*Update after attempting to compare two datasets i've decided to just display one dataset as the amount of data made the page so long, I'm attempting to make it into a graph potentially using python (matplotlib or plotly)
*Update two i picked a weird data set and not a very good one... Since its monthly temperatures it just goes up and down on the graph but I'm sticking with it
I want to add music playing in the backround (sucess!, if you want to listen the bar is at the bottom of the page)
The content plan for each page is as follows:
Home (index.html) will be a simple overview of who I am and what im learning with a contact form at the bottom
About (about.html) will be a more in depth look into me and who I am.
Media (media.html) Will be a list of embedded youtube videos or other media with a title and a short description of the video
Data (data.html) Will be the dataset from ourworldindata.org

My design decisions are pretty simple, I want everything to be in colors that I like (possibly a pink / blue theme?) with a simple layout (https://wireframe.cc/zfLBuF) (if this link expires it is a rectangle at the top with a navigational bar and then the main content underneath slightly thinner and then a footer at the bottom the same width but slightly shorter than the navigator bar)
Typography wise I'm using Segoe UI as I enjoy how it looks

Tools used:
python with matplotlib for my regions.svg table
ourworldindata for the dataset
w3schools for simple tutorials
I used CSV to HTML converters to display my data originally however decided to make it a graph with matplotlib for a "cleaner" result.
I used VScode as my main code editor

HTML began its life in 1991 when Tim Berners-Lee created the first HTML, it had eighteen tags to begin with. Later on numbered versions were created, HTML 2.0 in 1995, 3.2 in 1997 and 4.01 in 1999. After that a group of browser makers continued the work and HTML 5 became the official standard for web development in 2014.

CSS began as CSS1 in 1996, CSS2 in 1998 and CSS2.1 in 2011. After CSS2.1 CSS was split into multiple modules which were developed and released separately from each other. Over time CSS replaced tags and made them "deprecated" that means that browsers will still understand them however they are no longer standard or recommended.

CSS evolved as the web needed it desperately, there was almost no way to change how a page looked so CSS was proposed in 1994 by Håkon Wium Lie, the idea was to have the HTML display the content and say what it is and have the CSS say how it looks in a different file.
//sources 
https://deweydex.github.io/dewlab/tutorials/how-html-and-css-got-here.html
//
Some tags I plan to use for HTML:
<nav> Navigational tag!, wraps a group of navigation links
<audio> Audio tag!, embeds a sound player
<body> Body tag! the main content of the page
<header> Header tag! the top section of the page
Some properties I plan to use for CSS:
width, width property! defines how wide things
color, color property! sets the color of text and other things
border, border property! draws a line around elements like buttons
font, font property! the font style