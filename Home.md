I am trying to get a timer to start when the first checkbox is checked and then end when the following one is checked.  And then I would like to get the total time it took to complete the task to appear after the checkbox.  

Here is my HTML
<body>
    <h1>
      <!-- This shows the heading of the entire checklist -->
        Master on Call Checklist
    </h1>

    <ul class="checklist ng-pristine ng-untouched ng-valid ng-isolate-scope ui-sortable" ui-sortable="sortableOptions" ng-model="task">
        
        <li> <!-- This puts a bullet point in front of the title-->
          <h2>            
            <!-- This shows the heading of task done after hours -->
            <a href="#"> <!-- This makes the title blue -->
              Done after regular work hours</a>
          </h2>
        </li>
        
        <li>  
          <h2>
            <!-- This shows the heading of task done during regular hours -->
            <a href="#">
              Done during regular work hours
            </a>
          </h2>
        </li>
          
        <li>
          <h2>
            <!-- This shows the heading of task that need to be constantly looked at -->
            <a href="#">
              Tasks that need to be constantly checked throughout the week
            </a>
          </h2>
        </li>
      
        <input type="checkbox" onclick="startTime();" id="field" name="field" value="">
          <p style="float:left;"></p>
            <!-- Heading to review cameras and adjest as needed -->
          <a>
            Review cameras and adjest as needed
          </a>
        <input type="checkbox" onclick="setTime();" id="field" name="field" value="">
      
        <br>
          <input type="checkbox">
            <p style="float:left;"></p>
              <!-- Heading to review change approvals -->
            <a>
              Review change approvals
            </a>
            <input type="checkbox">
            
        <br>
          <input type="checkbox">
            <p style="float:left;"></p>
              <!-- Heading to review ServiceNow incident(s) -->
            <a>
              Review ServiceNow incident request tickets
            </a>
          <input type="checkbox">
      
      <li>
          <h2>
              <!-- This shows the heading Firewall -->
            <a href="#">
              FireWall
            </a>
          </h2>
      </li>

        <input type="checkbox">
          <p style="float:left;">
          </p>
            <!-- Shows the heading Look at ACC -->
          <a>
            Look at ACC
          </a>
        <input type="checkbox">

**Here is some of the JS I tried to use to get my program to work**

var getTimeStamp;
var startTime;
var endTime;

function getTimeStamp(){
  if(startTime = true){
    alert(new Date());
  }
}


//function getTimeStamp(){
//  var now = new Date();
//  return ((now.getMonth() + 1) + '/' + (now.getDate()) + '/' + (now.getFullYear() + " " + now.getHours() + ':' + 
//  ((now.getMinutes() < 10) ? ("0" + now.getMinutes()) : (now.getMinutes())) + ':' + ((now.getSeconds() < 10) ? ("0" + now.getSeconds()) : (now.getSeconds())));
//}


//function setTime(){
//  docment.getElementById('field').value = getTimeStamp();
//}


//var start = new Date();
//  alert("This might be working if you see this.");
//  var end = new Date();
  
//  var difference = end.getTime() - start.getTime();
  
//  alert("It took " + difference + " to complete your task");