## Find an invite link

If you need to find an invite link go to https://www.tira.io/admin/plugins/explorer and execute the "Last invites created" query.

## Add a dropdown to the navigation bar

Discourse provides the possibility to add custom HTML and CSS to a theme. We use this to add a custom dropdown menu in the navigation bar in combination with the "Custom Header Links" component.

1. Go to `Admin > Customize > Themes`
2. Make sure the "Custom Header Links" component is installed in the `Components` tab. If not see how to do so [here](https://meta.discourse.org/t/custom-header-links/90588).
3. Add a custom header using the component. This will just be a link for now. We will modify it to be a dropdown in a minute.
4. Include the component in your standard theme or in all themes. There might be color issues you have to resolve manually if you allow users to use different themes.
5. Navigate to your standard theme and click "Edit CSS/HTML"
6. In the `</head>` tab add the following and add links as you wish
``` js
<script type="text/discourse-plugin" version="0.8">
    insertDropdown();
    api.onPageChange(() => {
        insertDropdown();
    });
    
    function insertDropdown() {
        setTimeout(() => {
                document.getElementsByClassName("<text_of_your_custom_header_link>-custom-header-links")[0].innerHTML = 
                `<div id="dropdown">
                  <a title="<title_of_your_custom_header_link>" href="<url_of_your_custom_header_link>" target="_self"><text_of_your_custom_header_link></a>
                  <span class="caret"></span>
                  <div class="dropdown-content">
                    <a title="Example" href="https://www.example.com" target="_self">Example</a>
                    ... your custom links ...
                  </div>
                </div>`;
            }, 200);
    }
</script>
``` 
7. In the CSS tab edit the style as you wish. This will be live right after you click "Save".
   
   Example:
``` css
/* Custom header dropdown */
#dropdown {
    position: relative;
    display: inline-block;
    font-size: 1.1em;
    font-family: "Liberation Sans", "Noto Sans", "Verdana", sans-serif;
}

.caret {
    margin-left: -5px;
    margin-right: 15px;
    border-top: 4px solid;
    border-left: 4px solid transparent;
    border-right: 4px solid transparent;
    color: #FFF;
}

#dropdown .dropdown-content {
    position: absolute;
    z-index: 1;
    display: none;
    min-width: 160px;
    padding: 5px 0;
    border-radius: 5px;
    box-shadow: 0 6px 12px rgba(0,0,0,0.3);
    border: 2px solid rgba(0,0,0,0.15);
    background-color: #444;
    color: rgba(255,255,255,0.75);
    font-size: 0.83333em;
}

#dropdown:hover .dropdown-content {
    display: block;
}

.dropdown-content a:hover, .dropdown-content a:visited:hover {
    background-color: #666;
}

.dropdown-content a, .dropdown-content a:visited{
    display: block;
    font-family: 'Lato', 'Helvetica', 'Arial';
    text-decoration: none;
}

.custom-header-links .headerLink a {
    color: #FFF !important;
}
```


## General Troubleshooting
### Database Trouble
Often times when updating the instance there can be changes in the database regarding new tables or columns, which will differ your persistent database state from the state Discourse wants it to be on.
This can lead to various disfunctionality and can often times be solved by running `rake multisite:migrate` inside the Discourse instances pod.

Disfunctionalities that occured and were solved by this include:
 - mail not being able to be sent

A look into `{your-domain}/logs` can also give you hints what went wrong and will often times suggest you to migrate.

### Quick need to change settings
Discourses main settings that can not be changed from within the UI are stored in your deployment at `/var/www/discourse/config/discourse.conf`. Even though this is discouraged since it is not persistent, for quick changes (e.g. domain name or SMTP user data) manually change them there and execute `sv restart unicorn`.
To make such changes permanent you have to change the information in the image building process.
