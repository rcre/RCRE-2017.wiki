This document outlines standards for layout and design on rcre.com

## Website Changes Workflow

### Step 1: Problem Submission
Theme errors and feature requests => Github Issue
Typos and content changes => Slack Channel #webdev

[ Slack Channel #webdev pushes automatically to Github Issues ]
Organize accordingly to severity in the GitHub Project

### Step 2: Local Server
Make changes in the local code / Server side code
Verify Error has been corrected

Comment out all changes in Github
Document theme version change in CHANGELOG.md
Document theme version change in style.css
Commit Version Update to Github

Build Project via Codekit
Zip theme and rename “rcre-2017-theme”

### Step 3: Live Server
Switch theme to RESOURCE Switch
Upload new theme
Activate new theme
Refresh Godaddy Cache
Verify Error has been corrected
Close issue in Github

### Vesioning

> 0.0.1 - Quick fixes and emergency problems (~ As Requested)

> 0.1.0 - Major fixes and adding minor features (~ Weekly)

> 1.0.0 - Major Enhancements and Features are added (~ Monthly)

## General

- No longer using WPTypes for page/post excerpt, but using the native Wordpress post_excerpt
- Specialty and Service Taxonomies should redirect to the corresponding pages, not archives

## Image Standards

- Header photo dimensions are 1920px x 1080px
- Social Media photo dimensions?
- Case study logos should be saved as 90px wide

## Analytics

- Google Analytics is where we gather information about the users on our site
- Google Search Console shows how people interact with our site in Google search

## Contact

- The contact form feeds into Apto (Salesforce)
- Website Feedback -> getfeedback.com

## DNS and Domains

- http://resource.properties redirects to https://rcre.com/search-properties/
- https://rcre.com is the default not "www"

## Post Types

### employee

-

### case-study

### listing
Title - Name or Address of the Property
Headline - Subject line, or main selling tagline of the property (Try to make this interesting)

### research-report