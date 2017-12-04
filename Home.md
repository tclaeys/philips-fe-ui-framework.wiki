# Philips - AEM - UI Framework foundation #

<!-- toc -->

* [Getting started](#getting-started)
   * [Component based](#component-based)
   * [Responsive](#responsive)
       * [Breakpoints](#breakpoints)
       * [Images](#images)
   * [Browser and device support](#browser-and-device-support)
   * [Internationalization](#internationalization)
       * [RTL support](#rtl-support)
   * [Page template](#page-template)
       * [2014 Rebranding design](#2014-rebranding-design)
       * [2013 SUJ design](#2013-suj-design)
* [CSS](#css)
   * [Overview](#overview)
       * [HTML5](#html5)
       * [Mobile first](#mobile-first)
   * [Grid system](#grid-system)
       * [Responsive](#responsive)
       * [Container](#container)
       * [Width](#width)
       * [Offset](#offset)
       * [Ordering](#ordering)
       * [Images](#images)
   * [Layout](#layout)
       * [Restricted content width](#restricted-content-width)
       * [Horizontal spacing](#horizontal-spacing)
       * [Vertical spacing](#vertical-spacing)
   * [Helper styles](#helper-styles)
* [Theming](#theming)
* [Development](#development)
   * [Source code](#source-code)
   * [Coding guidelines](#coding-guidelines)
       * [Javascript](#javascript)
       * [CSS](#css)
       * [SEO / Accessibility](#seo-accessibility)
       * [IE8 support](#ie8-support)
       * [Name convention](#name-convention)
       * [Documentation](#documentation)
       * [Quality](#quality)
       * [Theming](#theming)
       * [Dependencies](#dependencies)
   * [Component coding guidelines](#component-coding-guidelines)
       * [Important practices](#important-practices)
       * [Systematic aggregated component names](#systematic-aggregated-component-names)
       * [Scaffolding](#scaffolding)
       * [IE8](#ie8)
   * [Resources](#resources)
* [Revision history](#revision-history)

<!-- toc stop -->

# Getting started #

The framework is created to provide a solid UI base for all PIL AEM websites. The framework is front-end driven, platform agnostic, responsive, component based and compliant with the latest Philips Brand Identity guidelines.


**Target audience**

This technical documentation is meant for anyone who's interested in PIL AEM UI component development, varying from Philips UI developers to external agencies.

See the [Revision history](#revision-history) to get an overview on the latest document updates.

**Scope**

This document covers the state of the framework implemented in the Philips PIL AEM foundation-base module.

## Component based ##
All code is component based, providing re-usable building blocks that are in line with the latest Philips Brand Identity guide lines.

Code structure:

- Global CSS
	- Atomic components
		- *Aggregated components*

## Responsive ##
The framework is fully responsive by design.

### Breakpoints ###
Available breakpoints:

* XS (extra small): < 451px
* S (small): 451px - 700px
* M (medium): 701px - 960px
* L (large): > 960px

### Images ###
Images needs to be fluid and adaptive. For each breakpoint an optimized resolution of the image needs to be delivered. This will increase performance, as lower resolution images can be delivered to for example mobile devices.

Since HTML5 is currently lacking a standardized adaptive image approach, we are using [Picturefill](https://github.com/scottjehl/picturefill) as a solution until HTML5 has evolved and browsers have adopted the standard.   Picturefill is a clientside solution, meaning that the correct image will be loaded via JavaScript based on media queries. No server side Device Capability detection is required for this approach.

	<span data-picture data-alt="A giant stone face at The Bayon temple in Angkor Thom, Cambodia">
        <span data-src="small.jpg"></span>
        <span data-src="medium.jpg"     data-media="(min-width: 400px)"></span>
        <span data-src="large.jpg"      data-media="(min-width: 800px)"></span>
        <span data-src="extralarge.jpg" data-media="(min-width: 1000px)"></span>

        <!-- Fallback content for non-JS browsers. Same img src as the initial, unqualified source element. -->
        <noscript>
            <img src="small.jpg" alt="A giant stone face at The Bayon temple in Angkor Thom, Cambodia">
        </noscript>
    </span>

All images used within Philips responsive components should use this solution.  By having the solution in one component it can easily be switched in the future.


## Browser and device support ##

Responsive design techniques should be employed to ensure that we build a flexible experience that looks good at all reasonable viewport sizes, not just specific device dimensions.
The experience should be tested in the following browsers and devices:

* Desktop
	- Internet Explorer 8+; Windows XP / Vista / 7 / 8
	- Firefox (latest stable); Windows XP / Vista / 7 / 8, OS 10.6+
	- Chrome (latest stable); Windows XP / Vista / 7 / 8, OS 10.6+
	- Safari (latest stable); OS 10.6+
* Mobile
	- iPhone 5 (iOS 6+, Safari) – 1136x640 (326 DPI)
	- Samsung Galaxy S III (Android 4.1+, Google Chrome) – 720x1280 (306 DPI)
	- Nexus 4 (Android 4.2+, Google Chrome) – 768x1280 (320 DPI)
* Tablet
	- iPad 3 & 4 (iOS 6+, Safari) – 2048x1536 (264 DPI)
	- iPad mini (iOS 6+, Safari) – 1024x768 (163 DPI)
	- Nexus 7 (Android 4.1+, Google Chrome) – 1280×800 (216 DPI)

## Internationalization ##

### RTL support###
Right to left text direction mode is currently not supported by the framework.

## Page template ##

See the foundation (-base) templates below, which contains the minimum implementation. 

**Important:** These templates uses hard-coded production links containing compiled code. At the time of writing this documentation there is no ability to export the UI framework as a local package. This page template should be used only for development purposes.

### 2014 Rebranding design ###

	<!DOCTYPE html>
	<!--[if lt IE 8]>
	<html lang="en" class="no-js ltie8"> <![endif]-->
	<!--[if IE 8]>
	<html lang="en" class="no-js ie8"> <![endif]-->
	<!--[if IE 9]>
	<html lang="en" class="no-js ie9"> <![endif]-->
	<!--[if (gt IE 9)|!(IE)]><!-->
	<html class="no-js non-ie" lang="en">
	<!--<![endif]-->
	<head>
	<meta name="description" content="Philips - rebrand template">
	    <meta charset="utf-8">
	    <meta http-equiv="X-UA-Compatible" content="IE=edge">
	    <meta name="viewport" content="width=device-width, initial-scale=1">
	    <title>2014 Rebranding design - PIL AEM foundation base template</title>
	    <link rel="apple-touch-icon" href="http://www.philips.co.uk/etc/philips/clientlibs/foundation-base/clientlibs-css-rb2014/img/favicon/favicon-hd.png">
	    <link rel="icon" href="http://www.philips.co.uk/etc/philips/clientlibs/foundation-base/clientlibs-css-rb2014/img/favicon/favicon-s.png">
	    <!--[if IE]>
	    <link rel="shortcut icon" href="http://www.philips.co.uk/etc/philips/clientlibs/foundation-base/clientlibs-css-rb2014/img/favicon/favicon.ico">
	    <![endif]-->
	    <meta name="msapplication-TileColor" content="#ffffff">
	    <meta name="msapplication-TileImage" content="http://www.philips.co.uk/etc/philips/clientlibs/foundation-base/clientlibs-css-rb2014/img/favicon/favicon-hd.png">
	    <link rel="stylesheet" href="http://www.philips.co.uk/etc/philips/clientlibs/foundation-base/clientlibs-css-rb2014.min.css">
	    <script src="http://www.crsc.philips.com/crsc/scripts/_page.webfont.all.js"></script>
	    <script type="text/javascript">
	        if (typeof _page !== 'undefined') {
	            _page.webfont.load({lang: 'en'}, 'centrale_sans_book', 'centrale_sans_bold', 'centrale_sans_bold_italic', 'centrale_sans_xbold', 'centrale_sans_light', 'centrale_sans_light_italic');
	        }
	    </script>
	    <script src="http://www.philips.co.uk/etc/philips/clientlibs/foundation-base/clientlibs-headlib.min.js"></script>
	</head>
	<body>
	
	    <div>
	        Put your component code here...
	    </div>
	
	    <!--[if lt IE 9]>
	    <script src="http://www.philips.co.uk/etc/philips/clientlibs/foundation-base/jquery/jquery-1x.min.js"></script>
	    <![endif]-->
	    <!--[if gte IE 9]><!-->
	    <script src="http://www.philips.co.uk/etc/philips/clientlibs/foundation-base/jquery/jquery.min.js"></script>
	    <!--<![endif]-->
	    <!--[if lt IE 10]>
	    <script src="http://www.philips.co.uk/etc/philips/clientlibs/foundation-base/jquery/jquery-easing.min.js"></script>
	    <![endif]-->
	    <!--[if gte IE 10]><!-->
	    <script src="http://www.philips.co.uk/etc/philips/clientlibs/foundation-base/jquery/jquery-animate.min.js"></script>
	    <!--<![endif]-->
	    <script src="http://www.philips.co.uk/etc/philips/clientlibs/foundation-base/clientlibs.min.js"></script>
	    <script>
	        window.philips = window.philips || {};
	        philips.context = {
	            sector: 'CP',
	            locale: {
	                country: 'gb',
	                language: 'en',
	                code: 'en_GB'
	            },
	            page: {
	                pageName: 'template'
	            }
	        };
	    </script>
	    <script>
	        philips.context.tracking = philips.context.tracking || {};
	        philips.context.tracking.eloqua = philips.context.tracking.eloqua || {};
	        philips.context.tracking.ignitionone = philips.context.tracking.ignitionone || {};
	        philips.context.tracking.usabilla = philips.context.tracking.usabilla || {};
	    </script>
	</body>
	</html>


### 2013 SUJ design ###


	<!DOCTYPE html>
	<!--[if lt IE 8]>
	<html lang="en" class="no-js ltie8"> <![endif]-->
	<!--[if IE 8]>
	<html lang="en" class="no-js ie8"> <![endif]-->
	<!--[if IE 9]>
	<html lang="en" class="no-js ie9"> <![endif]-->
	<!--[if (gt IE 9)|!(IE)]><!-->
	<html class="no-js non-ie" lang="en">
	<!--<![endif]-->
	<head>
	    <meta charset="utf-8">
	    <meta http-equiv="X-UA-Compatible" content="IE=edge">
	    <meta name="viewport" content="width=device-width, initial-scale=1">
	    <title>2013 SUJ design - PIL AEM foundation base template</title>
	    <link rel="apple-touch-icon" href="http://www.philips.co.uk/etc/philips/clientlibs/foundation-base/clientlibs-css/img/favicon/favicon-hd.png">
	    <link rel="icon" href="http://www.philips.co.uk/etc/philips/clientlibs/foundation-base/clientlibs-css/img/favicon/favicon-s.png">
	    <!--[if IE]>
	    <link rel="shortcut icon" href="http://www.philips.co.uk/etc/philips/clientlibs/foundation-base/clientlibs-css/img/favicon/favicon.ico">
	    <![endif]-->
	    <meta name="msapplication-TileColor" content="#ffffff">
	    <meta name="msapplication-TileImage" content="http://www.philips.co.uk/etc/philips/clientlibs/foundation-base/clientlibs-css/img/favicon/favicon-hd.png">
	    <link rel="stylesheet" href="http://www.philips.co.uk/etc/philips/clientlibs/foundation-base/clientlibs-css.min.css">
		<script src="http://www.crsc.philips.com/crsc/scripts/_page.webfont.all.js"></script>
	    <script type="text/javascript">
	        if (typeof _page !== 'undefined') {
	            _page.webfont.load('gs_light_regular');
	            _page.webfont.load('gs_regular');
	        }
	    </script>
		<script src="http://www.philips.co.uk/etc/philips/clientlibs/foundation-base/clientlibs-headlib.min.js"></script>
	</head>
	<body>
	
	    <div>
	        Put your component code here...
	    </div>
	
		<!--[if lt IE 9]>
	    <script src="http://www.philips.co.uk/etc/philips/clientlibs/foundation-base/jquery/jquery-1x.min.js"></script>
	    <![endif]-->
	    <!--[if gte IE 9]><!-->
	    <script src="http://www.philips.co.uk/etc/philips/clientlibs/foundation-base/jquery/jquery.min.js"></script>
	    <!--<![endif]-->
	    <!--[if lt IE 10]>
	    <script src="http://www.philips.co.uk/etc/philips/clientlibs/foundation-base/jquery/jquery-easing.min.js"></script>
	    <![endif]-->
	    <!--[if gte IE 10]><!-->
	    <script src="http://www.philips.co.uk/etc/philips/clientlibs/foundation-base/jquery/jquery-animate.min.js"></script>
	    <!--<![endif]-->
		<script src="http://www.philips.co.uk/etc/philips/clientlibs/foundation-base/clientlibs.min.js"></script>
	</body>
	</html>

# CSS #

## Overview ##

### HTML5 ###

*doctype*

The framework uses HTML elements and CSS properties that requires the HTML5 doctype to be on the top of your HTML page.

	<!DOCTYPE html>

*html tag*

When accommodating older versions of Internet Explorer, use conditional comments to apply version-specific class names to the <html> element. Do not conditionally load external CSS files or apply said class names to the <body> element, as these approaches will block further downloads until the CSS files have been retrieved.

Required html tag (to be put below the HTML5 doc type):

	<!--[if lt IE 8]><html lang="en" class="no-js ltie8"><![endif]-->
	<!--[if IE 8]><html lang="en" class="no-js ie8"><![endif]-->
	<!--[if IE 9]><html lang="en" class="no-js ie9"><![endif]-->
	<!--[if (gt IE 9)|!(IE)]><!-->
	<html lang="en" class="no-js non-ie">
	<!--<![endif]-->

*Meta X-UA-Compatible tag*

	<meta http-equiv="X-UA-Compatible" content="IE=edge">

### Mobile first ###

To make sure that all components are rendered properly on all devices, and touch zooming is enabled, add the following tag in the head:

	<meta name="viewport" content="width=device-width, initial-scale=1">

## Grid system ##

### Responsive ###

The grid system is based on the following breakpoints:

* XS (extra small): < 451px
* S (small): 451px - 700px
* M (medium): 701px - 960px
* L (large): > 960px

*Relative colum widths*

The design specification follows the following convention regarding number of columns per breakpoint:
As we are using relative class names these numbers are not set in stone from a technical point of view. By using class names like p-one-whole, instead of p-cols12 it doesn’t matter what the maximum designed amount of columns for a breakpoint is, one-whole always will mean one-whole (or 100% width), whereas p-cols12 means 100% on a 12 column grid, but 50% on a 24 column grid.

### Container ###

grid.less: contains the base grid classes.

Container class to start a grid:

* p-grid

Container class to start a grid without inner gutters:

* p-grid-no-gutter

**Important:** The class "p-grid-full-bleed" has been deleted, since it was not used and in broken state. Please use "p-grid-no-gutter" instead.

*Breakpoint specific*
 
* p-xs-grid-no-gutter
* p-s-grid-no-gutter
* p-m-grid-no-gutter
* p-l-grid-no-gutter

Container class to start a grid item (column):

* p-grid-item

**Important**: The grid does not contain outer gutters, but only inner gutters between columns.

### Width ###

grid-widths.less: generates the classes for each breakpoint to set the width of grid items.
Available widths:

* p-one-whole
* p-one-half
* p-one-third
* p-two-thirds
* p-one-quarter
* p-three-quarters
* p-one-fifth
* p-two-fifths
* p-three-fifths
* p-four-fifths
* p-one-sixth
* p-five-sixths
* p-one-eighth
* p-three-eighths
* p-five-eighths
* p-seven-eighths
* p-one-tenth
* p-three-tenths
* p-seven-tenths
* p-nine-tenths
* p-one-twelfth
* p-five-twelfths
* p-seven-twelfths
* p-eleven-twelfths

*Breakpoint specific*

Specific widths can be applied per breakpoint:

* p-xs-one-whole
* p-s-one-half
* p-m-one-third
* p-l-two-thirds
* …

### Offset ###
Offset grid items (per breakpoint) to the right using margins.

grid-offset.less: generates the classes to push grid items to the right using margins.

*Default*

* p-offset-one-whole
* p-offset-one-half
* p-offset-one-third
* p-offset-two-thirds
* …

*Breakpoint specific*

* p-offset-xs-one-whole
* p-offset-s-one-half
* p-offset-m-one-third
* p-offset-l-two-thirds
* …

### Ordering ###
Re-order grid items visually (per breakpoint), regardless of the markup structure.

__Push__

grid-push.less: generates the classes to push grid items to the right.

*Default*

* p-push-one-whole
* p-push-one-half
* p-push-one-third
* p-push-two-thirds
* ...

*Breakpoint specific*
 
* p-push-xs-one-whole
* p-push-s-one-half
* p-push-m-one-third
* p-push-l-two-thirds
* …

__Pull__

grid-pull.less: generates the classes to push grid items to the left.

*Default*

* p-pull-one-whole
* p-pull-one-half
* p-pull-one-third
* p-pull-two-thirds
* …

*Breakpoint specific*

* p-pull-xs-one-whole
* p-pull-s-one-half
* p-pull-m-one-third
* p-pull-l-two-thirds
* …

### Images ###

The maximum width of images in a grid item is set to 100%.

## Layout ##

Available layout specific class names located in layout.less:

### Restricted content width

Content (excl. background properties) is restricted to a maximum width of 960 pixels and is horizontally centered.

Use the following layout markup to apply the content width automatically:

	<div class="p-layout-row">
		<div class="p-layout-inner">
			<!-- Your content -->
		</div>
	</div>

### Horizontal spacing ###

Horizontal spacing between elements is controlled via the [grid system](#grid-system). Since the grid doesn't have outer gutters by default, there will be no space between the grid and the viewport. To make sure that there is always is enough space between an element and the viewport, regardless of breakpoint, use the class below on **row based** elements:

* p-row-gutter

The class takes care of proper spacing per breakpoint.

### Vertical spacing ###

The listed spacing classes below match the Philips Ratio vertical spacing defined in the Philips brand guidelines.

#### Base ####

*Philips ratio identifiers:*

* a = 14px
* b = 20px
* c = 34px
* d = 54px
* e = 86px


__Top__

* p-spacing-top-none
* p-spacing-top-a
* p-spacing-top-b
* p-spacing-top-c
* p-spacing-top-d
* p-spacing-top-e

*Breakpoint specific*

* p-[xs-l]-spacing-top-[none|a-e]

__Bottom__

* p-spacing-bottom-none
* p-spacing-bottom-a
* p-spacing-bottom-b
* p-spacing-bottom-c
* p-spacing-bottom-d
* p-spacing-bottom-e

*Breakpoint specific*

* p-[xs-l]-spacing-bottom-[none|a-e]

#### Component ####

* p-comp-spacing-top
* p-comp-spacing-bottom


## Helper styles ##

Available helper class names located in utilities.less:

*Clear floats* 

Simple clear elements per breakpoint.

* p-clear
* p-xs-clear
* p-s-clear
* p-m-clear
* p-l-clear

Full clear element. The element will start on a new row, by clearing the floats of previous sibling elements.

* p-clearfix

*Visibility*

Hide elements (for everyone) per breakpoint.

* p-hidden
* p-xs-hidden
* p-s-hidden
* p-m-hidden
* p-l-hidden

Hide only visually, but have it available for screenreaders.

* p-visuallyhidden

Extends the p-visuallyhidden class to allow the element to be focusable when navigated to via the keyboard.
  
* p-visuallyhidden.p-focusable
	

# Theming #
Theming is supported to enable the requirement to use color combinations and gradients for a group of pages. Within the group of pages, all components are affected by theming. Components have a default and inverted state. The inverted state is required to retain contrast and legibility, when positioned on light or dark backgrounds. 

Theming is implementend using LESS CSS pre-compiler, which uses:

- Variables
- Built-in methods to calculate colors. 

A theme consists out of a super set of 15 LESS color variables (@color1 - @color15), which may be used when creating a new theme.

# Development #
This section is meant for everyone who contributes to the development of Philips AEM - UI framework components.

## Source code ##

Front-end code base folder **pattern**:

	[codebase]
	├── fonts
	├── img
	├── js/
	│   ├── philips/
	│   │   ├── components/
	│	│   │   ├── aggregated
	│	│   │   └── atomic
	│   │   ├── events
	│   │   ├── libs
	│   │   ├── responsive
	│   │   └──utilities
	│   └── vendor
	└── less

Be aware that above folder pattern is implemented within AEM using native clientlibs per module.

## Coding guidelines ##
These specific coding guidelines are an addition to the global [Philips AEM – Front End Guidelines document](https://share-intra.philips.com/sites/STS20120716151503/Shared%20Documents/WIKI%20content/Standards%20and%20guidelines/CQ%20Front%20End%20Guidelines.docx).

### Javascript ###
* All global variables should be added to the window.philips namespace (or a sub namespace, such as window.philips.utilities).
* Following the Single Responsibility Principle, JavaScript components should be broken up into separate files, much like classes in traditional OO language.
* These files should be minified and concatenated as part of the AEM clientlibs approach.
* Components should follow the either the constructor, module, or jQuery plugin pattern, depending on use case.
* Components (and thus instances) should have a public initialization method, allowing for (re-) initialization on demand.

### CSS ###
Most best CSS best practices are intended to minimize payload, improve rendering efficiency, and promote readability. One thing often missing is an organizational approach. We intend to follow the principles of scalable and modular architecture for CSS, or SMACSS. Some additional recommended practices are as follows:

* Only use class selectors for styling (Do not use ID selectors!)
* Use as much as possible class based styling (over tag selectors), separating markup (structure) from styling. This allows flexibility of reorganizing the HTML markup without affecting the styling. Always apply this technique on sensitive SEO markup elements, such as headers (h1-h6).
* Use !important for state only (this includes overriding inline CSS values set by JavaScript)
* Use icon fonts and sprite sheets for background images. Use data URI's sparingly; only for small images (<4KB). Take theming into account.
Use dynamically generated content (e.g., :before and :after pseudo-selectors) for simple images and in place of non-semantic DOM elements, where possible
* Create class-based mixins for CSS animations and states to promote code reuse.
* Keep CSS selector nesting levels as low as possible. Maximum levels allowed: 5.
* Use LESS 1.3.0 as CSS pre-compiler language, since it’s natively supported by AEM 5.6.

### SEO / Accessibility ###
* Use legacy (X)HTML document outline approach which requires a strict heading structure: only a single `<h1>` tag per page is allowed. Use `<h1>` tag for primary document header and use logically `<h2>` to `<h6>` for subsequent headers. HTML5 document outline structure is not recommended, as the user agent (browser/crawler/screenreader) support is very limited. AEM integration takes care about the strict header structure.

### IE8 support ###
Since IE8 lacks native responsive instruments (media queries) and being a desktop browser, it has been decided to render all IE8 components in desktop view, using breakpoint Large. See below how the framework and it's components are technically implementing this behavior.

**Framework behavior**

*Javascript*

Browser resizes causes breakpoint event changes to be fired. But breakpoint event listeners will always receive the enforced Large breakpoint mode. This will not impact your functionality.

*CSS*

All framework base layout CSS (i.e. grid and atomic components)
have been adapted to always render breakpoint large for IE8.

**Component specific code**

*CSS*
Create IE8 specific styles for your component. Since the component CSS is mostly contained in media queries in LESS format, it’s quite easy to output breakpoint relevant CSS additionally for IE8.

### Name convention ###
Most of what we need to know about naming conventions is defined in the [Philips AEM – Front End Guidelines document](https://share-intra.philips.com/sites/STS20120716151503/Shared%20Documents/WIKI%20content/Standards%20and%20guidelines/CQ%20Front%20End%20Guidelines.docx). Here are some additional points to remember:

* Javascript variables, object properties (including namespace properties) should be camelCase. **Exception** to this rule is that a Javascript Class name should always start with a Capital.
* CSS class names, LESS variables and mixins should be lowercased. Use hyphens as delimiters.
* Filenames should be lowercase and hyphen-delimited.
* Use prefix (“p-”) for all class names and id’s in Javascript and CSS.
* Variables and namespace properties representing modules should parallel the names of the containing files, adjusting for these differences in convention.
* The directory structure should parallel the namespace hierarchy
As an example, /philips/components/atomic/checkbox.js contains a module assigned to the following namespace property: window.philips.components.atomic.checkbox.


### Documentation ###
Use JSDoc3 comment style for inline Javascript documentation. See [http://usejsdoc.org](http://usejsdoc.org).

* Document all public functions
* Document private functions where needed
* Tags:
  - @constant
  - @event
  - @fires
  - @namespace
  - @constructor
  - @instance
  - @memberOf
  - @method
  - @param
  - @private/public
  - @returns
  - @uses
  - @see

### Quality ###
Comply with the Philips Sonar Javascript rules:

* The latest Philips Sonar Javacscript profile can be found [here](http://10.128.41.183:9000/profiles/export?language=js&name=Philips%2520Javascript%2520Profile%2520%2528Sonar%2520Way%2529).
* Violations of types: *critical*, *blocker* and *major* are not allowed.
* Code duplication may not exceed 5%.

**Not able to run a Sonar check using your favorite IDE?**

Use the JSHint profile instead, which matches the Philips coding guidelines and styling.

	{
		// Environment options
		"devel": true,          	// Defines globals that are usually used for loggin/debugging
		"browser": true,        	// Defines globals exposed by modern browsers
		"jquery": true,         	// Defines globals exposed by the jQuery JavaScript library
		// Options
		"indent": 4,            	// Indent width: 4
		"eqeqeq": true,         	// Use ===
		"plusplus": false,      	// Allow ++
		"noempty": true,        	// Do not allow empty blocks
		"unused": true,         	// Disallow unused function arguments / variables
		"undef": true,          	// Warn about undefined vars
		"curly": true,          	// Use {} braces
		"maxdepth": 3,          	// Maxdepth of 3
		"maxparams": 7,        	 	// Maximum of 7 function arguments
		"trailing": false,      	// Suppress warning about trailing whitespace
		"nonew": true,          	// Assign constructor calls to a variable
		"forin": true,          	// Filter items in forin loops
		"laxcomma": true,       	// Suppress warning about the comma-first-style
		"quotmark": "single",   	// Use single quote style
		// Legacy options
		"es5": true,
		"white": false,
		"regexdash": true,
		"nomen": false
	}


### Theming ###
Theming is implemented using LESS variables. These variables are related to color values and are used throughout the framework by its components. See the hierarchy below:

- Global
- Module


#### Global ####

All theming variables of the global code (/site/, /atomics/ and /libs/ folders) are stored in a single global variables file, located in [codebase]/less/site/variables.less.

The variables are logically grouped together and ordered from global to specific (top - bottom).

#### Module ####

Theming variables used in module specific code (i.e. in aggregated components) should be stored at the top in the applicable component LESS code. Since variables are lazy loaded in LESS, overriding variables can always be done. The last variable override wins. 

See an example below for aggregated component d02-filters.less:

	/*
	Local variables
	---------------------------*/
	@d02-filters-border: @border-color;
	@d02-filters-border-inverted: @border-color-inverted;
	
	/*
	Defaults
	---------------------------*/
	.p-d02-filters {
	  	border-color: @d02-filters-border;
	}

	...

	/*
	Inverted
	---------------------------*/
	.p-d02-filters {
		&.p-inverted,
		.p-inverted & {
		  	border-color: @d02-filters-border-inverted;
		}
	}

Using variable reference assignments ```@d02-filters-border: @border-color``` allows overrides at multiple levels:

- At global level: @border-color value can be changed and get propagated to all the components that use the variable.
- At module (project) level: @d02-filters-border value can be changed specifically to override only that component specific color.


##### Rules #####
- Prevent maintenance effort styling components using CSS and icon fonts, over using images.
- Component variables should be named: [component-name-prefix]-[variable-name], for example: @d02-filters-border.
- Use logic variable names consistently, look at the names used in site/variables.less. The variable name contains logic that defines the property and state. Sample of names used in variables: bg, hover, inverted, color, border etc.
- Don't forget to add inverted style support for the component theming specific styles, when a component uses local theming variables.
- Avoid using hardcoded values, but refer to global variables that are available in the site/variables folder. 

### Dependencies ###

#### Vendor specific code ####

See a list of vendor specific Javascript files below:

**Minimum**

- CRSC webfont loader	
- Modernizr
- Picture fill				| Responsive images 		| picturefill.js
- Picture fill Lazy			| Responsive images lazy	| picturefill-lazy.js
- jQuery:
	- 1.x (<= IE8)									| jquery-1.10.2.min.js
	- 2.x (>= IE9)									| jquery-2.0.3.min.js
- jQuery animation plugins: 
	- easing (<= IE9)				| jQuery easing methods		| jquery.easing.min.js
	- animate-enhanced (>= IE10)	| jQuery CSS3 acceleration	| jquery.animate-enhanced.min.js
- jQuery Hammer 					| Touch/swipe behavior		| jquery.hammer.js

*Under investigation*

- IOS6 timers 				| IOS6 timer bug workaround		| ios6-timers.js
- Polyfill					| function bind + matchMedia 	| polyfill.js
	
**Component specific**

- jQuery Reel 				| 360 interaction 			| jquery.reel.js
- JQuery Validate 			| form validation 			| jquery.validate.min.js
- jQuery Validate password 	| form validation password	| jquery.validate.password.js
- jQuery place holder		| HTML5 place holder    	| jquery.placeholders.js 
- jQuery Timer Dot			| animate dots				| jquery.timerdot.js
- jQuery Array functions	| array utilities			| jquery.arrayUtilities.js
- jQuery Cookie				| cookie handling			| jquery.cookie.js
- jQuery Highlight			| highlighting text			| jquery.highlight.js
- jQuery Magnific popup		| responsive popup 			| jquery.magnific-popup.js
- jQuery XDomain			| IE8/9 cross domain request| xdr.js
- Raphael Stripped			| animate dots library  	| raphael.stripped.min.js 
- Trunk8					| truncate text				| trunk8.js
- Handlebars				| Handlerbars templating	| handlebars-v1.3.0.min.js

*Under investigation*

- jQuery UI custom effects	| extra animation effects	| jquery-ui-1.10.4.custom.slide.min.js
- jQuery UI date picker		| date picker				| jquery-ui-1.10.3.custom.min.js
- jQuery columnizer			| columns/ newspaper style	| jquery.columnizer.js
- jQuery deparam			| read query string params	| jquery.deparam.js

**Adding new vendor code**

Adding a new vendor code requires validation by a Techlead. This is required to avoid proliferation of libaries and plugins.

#### Icon font ####

The Philips icon font has been created recently and will be updated frequently. To avoid any misalignment and versioning issues of the font files the following procedure have been agreed upon:

- Philips IT is owner and maintains the icon font centrally.
- Requesting new icons should be done via Philips IT:
	- Send the required icons in SVG format to Philips IT ([Robert Coemans](mailto:robert.coemans@philips.com)). Make sure the SVG fonts are compatible with the Icomoon SVG import.
	- Philips IT will return an updated font file and required CSS, which can be used in your project (temporary).
	- HTML delivery for AEM integration containing icon font updates should be done carefully by Philips IT.

More information about the Philips icon font can be found below:

- [Icon font status](https://share-intra.philips.com/sites/STS20120716151503/Shared%20Documents/WIKI%20content/Standards%20and%20guidelines/Philips%20global%20icon%20font.xlsx)
- [Icon font source package](https://share-intra.philips.com/sites/STS20120716151503/Shared%20Documents/WIKI%20content/Standards%20and%20guidelines/Philips%20global%20icon%20font.zip)

## Component coding guidelines ##

### Important practices ###
* Make sure the component is mobile first. Note that there are edge cases, where a desktop-first approach might suit better. Consult your teach lead when having difficulties choosing the correct approach.
* Use responsive CSS grids for breakpoint specific behavior over Javascript DOM manipulation.
* Use atomic components. Before starting a component, first check which elements are already available by the framework to avoid any double work.
* Make sure the initial view of a component is rendered through server-side HTML and CSS, without the need for Javascript. This is best for UI rendering, avoiding unnecessary repaints.
* Always watch the CSS output closely, especially taking IE8 into account.
* Components should not have outer spacing (margin/padding) defined on the main component HTML element. Component spacing should be handled during integration on template level, respecting the layout/content model.  

### Systematic aggregated component names ###
For naming directories, files, classes and variables web-safe equivalents of the components codes are used. For example, a component with component code and name "AB_01 My First Component" is translated in detail below, adhering to the Philips naming conventions.

_Component file paths:_

	[codebase]
	├── img/
	│   └── ab01-my-first-component/
	│	    └── optional-image.png
	├── js/
	│   └── philips/
	│       └── components/
	│	      	└── aggregated
	│	         	└── ab01-my-first-component.js
	└── less/
	   	└── aggregated/
	      	└── ab01-my-first-component.less


_Component HTML and CSS classes:_

	<section class="p-ab01-my-first-component">
		<!-- content -->
	</section>

_Component Javascript namepacing:_

The javascript namespacing reflects the file path.

	philips.components.aggregated.ab01MyFirstComponent = (function(){ 

	});


#### Versioning ####
In case of minor changes or patches, and backwards compatibility can be guaranteed, no new version of the component needs to be created. All changes can be applied within the existing component source files.

When there is a need for major changes that do have impact, and cannot support backwards compatibility, a new version of a component needs to be created. Use the following version strings "v[integer] inside the source file naming. Version integer starts at 2 and is incremented for each version: 2,3,4,5 etc. See a sample below using version 2:

* ab01**v2**-my-first-component/optional-image.png
* ab01**v2**-my-first-component.js
	* philips.components.aggregated.ab01**v2**MyFirstComponent
* ab01**v2**-my-first-component.less
	* .p-ab01**v2**-my-first-component

### Scaffolding ###
If the component requires advanced behavior, use the predefined Javascript scaffold below.

**Important**: 

1. Make sure to replace **all** "scaffold" values by component specific values. 
2. Always remove scaffold variable/call references that are not used by the component.

#### Javascript ####
	/**
	 * Scaffold for new component.
	 * Namespace with a factory creating component instances on document.ready.
	 *
	 * @namespace
	 */
	philips.components.aggregated.x00Scaffold = (function($){
	    var
	        /**
	         * Collection of component instances.
	         *
	         * @member {Array} instances
	         * @memberOf philips.components.aggregated.x00Scaffold
	         * @access public
	         * @see x00ScaffoldInstance
	         */
	        instances = [],
	        // jQuery collection of component instances.
	        $components,
	        // Cache needed namespace objects.
	        events = philips.events,
	        responsive = philips.responsive,
	        mode = responsive.mode
	    ;

	    if($){
	        // Initialise components on document ready.
	        $(function(){
	            $components = $('.p-x00-scaffold');
	            $components.each(function () {
	                create(this);
	            });
	        });
	    }

	    /**
	     * Create a component.
	     *
	     * @memberOf philips.components.aggregated.x00Scaffold
	     * @access public
	     * @param {HTMLElement} component The component HTMLElement.
	     * @returns {x00ScaffoldInstance} The component instance.
	     */
	    function create(component){
	        var $component = $(component),
	            /**
	             * x00Scaffold instance.
	             * @namespace x00ScaffoldInstance
	             * @see philips.components.aggregated.x00Scaffold
	             * @instance
	             */
	            instance = {
	                toString: function(){return '[object X_00 Scaffold instance]';},
	                component: $component,
	                render: render
	                // Other possible public component instance methods.
	            }
	        ;

	        events.on(responsive.MODE_CHANGE, handleModeChange);
	        handleModeChange(null, null, philips.responsive.getMode());

	        // Call custom tracking function.
	        tracking();

	        // Store the instance in jQuery DOM element for later retrieval.
	        $component.data('x00Scaffold', instance);

	        // Push component to components Array instances list.
	        instances.push(instance);

	        /**
	         * Gets called whenever the responsive mode changes. Use this to make
	         * necessary changes to the Object or DOM.
	         *
	         * @todo Implement your own functionality.
	         * @memberOf x00ScaffoldInstance
	         * @access private
	         * @param {Object} e the event
	         * @param {String} fromMode @see philips.responsive.mode
	         * @param {String} toMode @see philips.responsive.mode
	         */
	        function handleModeChange(e, fromMode, toMode) {
	            if (toMode<mode.M) {
	                // Do something.
	            } else {
	                // Do something in reverse.
	            }
	        }

	        /**
	         * Tracking is used to track user interaction, add your custom code
	         * to track the different user interactions.
	         *
	         * @todo Implement your own functionality here.
	         * @member {Function} tracking
	         * @memberOf x00ScaffoldInstance
	         * @access private
	         */
	        function tracking() {
	            // Put custom tracking code here.
	        }

	        /**
	         * Optional public example method, you can use this for instance to re-render
	         * the component.
	         *
	         * @todo Implement your own functionality here.
	         * @member {Function} render
	         * @memberOf x00ScaffoldInstance
	         * @access public
	         */
	        function render() {

	        }

	        // Returns the instance.
	        return instance;
	    }

	    // Return the namespace.
	    return {
	        toString: function(){return '[object X_00 Scaffold]';},
	        instances: instances,
	        create: create
	        // Expose other component methods and/or variables.
	    };
	})(jQuery);

#### LESS ####
Use the style format below for any LESS file. **Important:** Make sure to remove all code which is not being used.

	/*
	Local variables
	---------------------------*/
	@variable: value;
	
	/*
	Local mixins
	---------------------------*/
	.mixin (@argument) {
	
	}
	
	/*
	Defaults
	---------------------------*/
	.p-componentname {
	
	}
	
	/*
	Min Width 0
	---------------------------*/
	.componentname-xs () {
	    .p-componentname {
	
	    }
	}
	
	/*
	Min Width 451
	---------------------------*/
	.componentname-s () {
	    .p-componentname {
	
	    }
	}
	
	/*
	Min Width 701
	---------------------------*/
	.componentname-m () {
	    .p-componentname {
	
	    }
	}
	
	/*
	Min Width 961
	---------------------------*/
	.componentname-l () {
	    .p-componentname {
	
	    }
	}
	
	@media @XS {
	    .componentname-xs();
	}
	
	@media @S {
	    .componentname-s();
	}
	
	@media @M {
	    .componentname-m();
	}
	
	@media @L {
	    .componentname-l();
	}
	
	.ie8 {
	    .componentname-xs();
	    .componentname-s();
	    .componentname-m();
	    .componentname-l();
	}


### IE8 ###

See below how to deal with breakpoint specific styles in conjunction with IE8 support.


	/*
	Defaults
	---------------------------*/
	.p-form {
	    background: red;
	}

	/*
	Min Width 451
	---------------------------*/
	.form-s() {
	   .p-form {
	        border: 1px;
	   }
	}

	/*
	Min Width 961
	---------------------------*/
	.form-l() {
	    .p-form {
	        border: 2px;
	   }
	}

	@media @S {
	    .form-s();
	}
	@media @L {
	    .form-l();
	}

	.ie8 {
	   // We only want large breakpoint styles on top of default styling
	   .form-l();
	}

Make sure to put all LESS mixin calls in the right order in the IE8 specific selector.

Do not use IE8 specific styles in breakpoint mixin’s
Don’t use any IE8 specific styles in mixins, but use them instead in the .ie8 selector. This avoids duplicated rules output. See an example below.

	// Bad example:
	.test-l()  {
	  .test {
	    color: red;
	    .ie8 & {
	      color: black;
	    }
	  }
	}

	@media @L {
	  .test-l();
	}

	.ie8 {
	  .test-l();
	}

Then in IE8 you might end up with following CSS rules:

	.ie8 .test { color: red; }              // THIS WILL BE APPLIED BUT SHOULD NOT
	.ie8 .ie8 .test { color: black; }       // THIS WILL NOT BE APPLIED BUT SHOULD

So unless you move IE8 specific rule to an IE8 wrapper, you get a double .ie8 prefix in a rule.

	// Good example:
	.test-l()  {
	  .test {
	    color: red;
	  }
	}

	@media @L {
	  .test-l();
	}

	.ie8 {
	  .test-l();
	  .test {
	    color: black;
	  }
	}

Then in IE8 you might end up with following CSS rules:

	.ie8 .test { color: red; }         // THIS WILL BE APPLIED
	.ie8 .test { color: black; }       // THIS WILL BE APPLIED AND OVERRIDES PREVIOUS RULE

## Resources ##
See a list of resources below that have inspired and helped us setting up the framework.

* [Bootstrap](http://www.getbootstrap.com)
* [Foundation](http://foundation.zurb.com)
* [Inuitcss Grid](https://github.com/inuitcss)

# Revision history
* 12/05-2017
        * Moved documentation to Github
* 13/03/2015
	* Updated the [rebranding template](#2014-rebranding-design).
	* Updated the section [grid container](#container) on the new gutter-less grid class. 
	* Added section [component versioning](#versioning).
* 29/12/2014
	* Applied CQ > AEM name updates and missing documentation links. 
	* Added [layout](#layout) chapter containing all layout specific class names.
	* Updated [html5](#html5) chapter with 'lower then IE8' conditional class.
* 07/11/2014
	* Various updates applied related to the new Rebranding 2014 design. 
	* Updated sections: CSS, Compontent coding guidelines and Page templates.
* 26/05/2014
	* Initial version