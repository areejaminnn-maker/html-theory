##Q1.What is HTML and what is the difference between HTML and HTML5?
     HTML stands for hyper text markup language .Basically it acts like a structure or a skeleton for websites.It is the initial step of building websites ,at this point we can also do SEO of a website by using the SEMANTIC tags so when the google crwal in our website it will provide good ranking to website.
     HTML and HTML 5 both are markup languages but HTML5 is the version of HTML with more improved tags(semantic tags) and better performance.
                      _______________________________  

##Q2.What are semantic HTML tags? Why are they important in web development?
    Semantic tags are the tags that holds clear meaning towards the content such as the tag <article> clearly describes the meaning that the information written in between this tag is an article about anything.
     Semantic tags hold much importance in web development.They improve accessibility and visibility towards the user , enhance SEO (search engines can index content more accurately), and make code significantly easier to read and maintain.
                      _______________________________ 

##Q3.What is the difference between <div> and <span> tags?
    <div> and <span> both are the tags in HTML but both plays a different role in web development as <div> is a block level element and <span> is an inline element or tag
    block level tags takes space of full block all width and height while inline tags only consume the space ehere they are written 
    block level starts with new line and inline tags  can continues with the same line 
                      _______________________________ 

##Q4.Explain the difference between block-level elements and inline elements?
    Block-level: These always start on a new line and stretch to the full width available (e.g., <div>, <h1>, <p>).
    Inline: These do not start on a new line and only take up the width of their content (e.g., <span>, <a>, <strong>).
    While writing tagline if we want to change colour of some sprcific word we can also use span for it.
                      _______________________________ 

##Q5.What is the purpose of the DOCTYPE declaration in HTML?
    When we work in a specific environment we must follow the syntax of that environment or language so the purpose og DOCTYPE is similar to it .When we declare doctype it tells that we are using latest version of HTML and if we dont declare it browser will feel confused what version we are using.
                     _______________________________ 

##Q6.What is the difference between id and class attributes?
    id: Must be unique within the entire document. It identifies one specific element.It is unique. IF we want to change one specific thing we use ID
    class: Can be used on multiple elements. It is used to group elements together for styling or scripting.If we want to change multiple items we use CLASS.
                     _______________________________ 
##Q7.How do you create a form in HTML? Which input types are commonly used?    
    To create the form in HTML we use FORM tag in it  
    such as:
    ```
    <form>
        <input type="text" name="username">
        <input type="email" name="email">
        <input type="password" name="password">
        <input type="submit" value="Submit">
    </form>
           ```
                     _______________________________ 

##Q8.What are meta tags in HTML and why are they used?    
    Meta tags are used in the <head> section of HTML code . It provide metadata about the HTML document, such as character sets, page descriptions, author information, and viewport details and height etc , which are used by browsers and search engines.
                     _______________________________ 

##Q9.Explain the purpose of the alt attribute in the <img> tag?
   alt attribute is used in image as an alternate text if our image fails to load it facilitate the user that what the image is about it provide user understanding of image
                     _______________________________ 

##Q10.How do you make an image clickable in HTML?
   Everthing that we write inside the anchor tag is clickable so we put our image tag inside the anchor tag<a>```
   <a href="https://example.com">
  <img src="image.jpg" alt="apple image">
   </a>
       ```
                    _______________________________ 

##Q11.What is the difference between JPG, PNG, SVG, and WebP image formats in web development?   
   
    All 4 are the formats of picture with different specification such as 
   JPG: This is for photos. It compress the picture so it loads fast, but it loses the detail of picture not very clear
   PNG: Used for icons and graphics. Its superpower is transparency we can have a logo without a background . It keeps the image sharp, but the file is usually a bit bigger.
   SVG: This is for logos. It’s not made of tiny dots; it’s made of math. You can make it as big as a building or as small as a button as a DLD asper my concept .
   WebP: This is the modern choice. It’s like the best version of the all formats. It keeps your website super fast (like a JPG) but gives you the high quality and features of a PNG.
                    _______________________________ 

##Q12.What are semantic tags introduced in HTML5 such as <header>, <footer>, <section> and <article>?
   <header>: Contains introductory content or navigational links top of webpage.
   <footer>: Contains footer information like copyrights or contact links end of website.
   <section>: Defines a grouping of content such as card carousels etc.
   <article>: Shows  independent, self-contained content (like a blog post).
                      _______________________________ 

##Q13.What is the difference between <script>, async, and defer in HTML?
   ALL three are tags in HTML with differ functionalities it is basically loading priority 
   <script> that loads (renders) on first priority in website 
   <async>it follows the functionality of an interupt message we studied in COAL as soon as the interupt arrives we work on that notification ratehr then the task we are performing earlier 
   <defer>it doesn't bother  with anything it completes it task first and then start the other task
                       _______________________________ 

##Q14.How do you embed audio and video in HTML5?
   By using audio and video tags 
   ```
   <video src="movie.mp4" controls></video>
   <audio src="song.mp3" controls></audio>
                                           ```
                        _______________________________ 
  
##Q15.What is the difference between relative paths and absolute paths in HTML?
   Relative Path: Tell about  a file relative to the current file's location  
   (e.g., images/photo.jpg).somehow short address
   Absolute Path: Provides the full URL including the protocol and domain 
   (e.g., https://example.com/images/photo.jpg).somehow the whole address with all attributes 

                   _______________________________ 

##Q16.What are data attributes in HTML (data-*)? Where are they used?   
   data-* attributes is "secret sticky notes" that we attach to  HTML elements. The browser ignore it , but JavaScript can read it to get extra information whenever it needs to.
   ```
   <button id="buy-btn" data-price="29.99">Buy Now</button> 
                                                            ```
    the data is written but it only shows when the user click on the button we get it through th javascript 
    ```
   const button = document.getElementById('buy-btn'); 
                                                    ```
                      _______________________________ 

##Q17.What is the purpose of the viewport meta tag in responsive web design?

   It controls the width and height of page through the devices without it the text can be unreadable for users .So basically it maintains readability according to screen sizes 
                     _______________________________ 

##Q18.How can you improve SEO using HTML?
   By proper usage of  <title> and <meta description> tags.
   by knowing and applying syntax of sematic tags such as carefull usage of heading tags <h1> to<h6> h1 is used atleast once in whole webpage and so on other tags.Use alt attributes on all images.
                     _______________________________ 

##Q19.What are accessibility best practices in HTML?
   Always use alt text for images.Use semantic HTML for proper structure.use high color contrast and labels for form inputs (<label for="id">).It shades good impression on user or client.
                     _______________________________ 

##Q20.What is the difference between <strong> vs <b> and <em> vs <i> tags?
   <strong> vs <b>: Both make text bold, but <strong> shows semantic importance (for screen readers), while <b> is for quick approch or as a short form but semantic tags should be preffered as per market and professionality .
   <em> vs <i>: Both make text italic, but <em> shows semantic significance , while <i> is used for quick approch or as a short form but semantic tags should be preffered as per market and professionality .

_______________________________________________________________________________________________       

