The front-end application has 5 main directories at its root:
* **assets:** holds static content, like images, fonts, and CSS
* **hooks:** holds a few custom utilities and react hooks (possibly better named lib)
* **layouts:** holds the components responsible for page layouts
* **pages:** holds the components of every single page of the application. Such components contain very minimal logic and are mostly made of other custom components put together to construct the page
* **components:** holds every other custom component in the application