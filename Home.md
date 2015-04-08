<div class="page_content">

<p class="fs200 bold">
Ayaskant's Blog
</p>

<span id="BlogContent"><div class="item_head">
<span class="item_head_span">
<span class="item_date_span">Wednesday, April 08, 2015</span>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
<span class="item_time_span">11:20:54 AM</span>
</span>
</div>
<div class="item_body">
<h3>Project based experiments - part 2</h3>

<p>
   After setting up the basic infrastructure, I made some progress in building the features. I started making basic UI on top of services created previous week. Though these features are not polished yet, they are minimally functional and usable at this point of time.
</p>

<ol>
    <li>
        Added feature of assigning roles to staff on a specific shift. The data was fetched from 3rd party API call.
    </li>
    <li>
        The feature of dispaying these data from 3rd party API to help user assign a role to a specific staff was implemented.
    </li>
    <li>
        The assigned role is then saved into MongoDB for further analysis. Mongoose ODM was used for the same.
    </li>
    <li>
        Feature of searching user based on their partial names was implemented. This bootstrap-anguar plugin was very easy to use, thanks to the documentation.
    </li>
    <li>
        Previously built authentication was integrated into the project. Log out feature is still pending.
    </li>
    
</ol></div>
<div class="item_head">
<span class="item_head_span">
<span class="item_date_span">Sunday, April 05, 2015</span>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
<span class="item_time_span">12:24:23 PM</span>
</span>
</div>
<div class="item_body">
<h3>Project based experiments</h3>

<p>
    Finally its project time!! Time to integrate all the technologies i have learnt. Am trying to build a responsibility allocation tool for snell library help desk staff. I will be using HTML 5, CSS 3, Angular JS, Passport JS, Express Js, Mongoose, MongoDB and node-rest-client 
</p>

<ol>
    <li>
        I started the project by making a design which will make the website look nice. Used bootstrapto ensure that it is responsive.
    </li>
    <li>
        I decided upon the data model and databse schema after that. used mongoose to create the data model on nodejs.
    </li>
    <li>
        The various routes were created for frontend routing on angular js
    </li>
    <li>
        Using node-rest-client and express.js, I was able to call the webservice and provide data to the browser. UI is pending for this.
    </li>
    <li>
        I was able to write a logic to search JSON data for a specific staff and return a list of all possible matches to the browser. The UI is pending.
    </li>
    
</ol></div>
<div class="item_head">
<span class="item_head_span">
<span class="item_date_span">Sunday, March 29, 2015</span>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
<span class="item_time_span">11:00:08 PM</span>
</span>
</div>
<div class="item_body">
<h3>Passport.js experiment</h3>

<p>
    Passport.js was very useful for authentication and session management. It provided all the features a framework for authentication should provide.
</p>

<ol>
    <li>
        The demonstration included login logout, signout and redirection.
    </li>
    
</ol></div>
<div class="item_head">
<span class="item_head_span">
<span class="item_date_span">Monday, March 09, 2015</span>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
<span class="item_time_span">2:41:28 PM</span>
</span>
</div>
<div class="item_body">
<h3>Node.JS experiments</h3>

<p>
    MongoDB was very different compared to relational DB like MySQL. The concept of no structure was new and thus there was some difficulty initially.
    But the ease of use became apparent along with the progress of experiments. Usage of mongoose along with MongoDB was very easy and provision of asynchronous calls is a huge feature in itself.
</p>

<ol>
    <li>
        MongoDB fetch data
    </li>
    <li>
        Persist data into mongoDB and get latest data using mongoose.
    </li>
    <li>
        Delete data using mongoose.
    </li>
    <li>
        Update data using mongoose
    </li>
    <li>
        Search for users based on partial username.
    </li>
</ol></div>
<div class="item_head">
<span class="item_head_span">
<span class="item_date_span">Sunday, March 08, 2015</span>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
<span class="item_time_span">6:53:48 AM</span>
</span>
</div>
<div class="item_body">
<h3>Node.JS experiments</h3>

<p>
    NodeJS is a very powerful javascript based server. Its asynchronous I/O allows it to be much more scalable with much less hardware compared to other servers based on other languages.
</p>

<ol>
    <li>
        NodeJS setup and test
    </li>
    <li>
        NodeJS JSON request and response
    </li>
    <li>
        NodeJS routing
    </li>
    <li>
        NodeJS acreate application and view application object
    </li>
    <li>
        Server side templating with Jade
    </li>
</ol></div>
</span>

</div>