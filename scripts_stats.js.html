<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="utf-8">
    <title>JSDoc: Source: scripts/stats.js</title>

    <script src="scripts/prettify/prettify.js"> </script>
    <script src="scripts/prettify/lang-css.js"> </script>
    <!--[if lt IE 9]>
      <script src="//html5shiv.googlecode.com/svn/trunk/html5.js"></script>
    <![endif]-->
    <link type="text/css" rel="stylesheet" href="styles/prettify-tomorrow.css">
    <link type="text/css" rel="stylesheet" href="styles/jsdoc-default.css">
</head>

<body>

<div id="main">

    <h1 class="page-title">Source: scripts/stats.js</h1>

    



    
    <section>
        <article>
            <pre class="prettyprint source linenums"><code>import { canChangeTask } from "./settings.js";

let currentTask = null;

window.addEventListener("DOMContentLoaded", () => {
  if (!window.localStorage.getItem("completed")) {
    window.localStorage.setItem("completed", "[]");
  } else {
    const completedTasks = JSON.parse(window.localStorage.getItem("completed"));
    const length = completedTasks.length;
    for (let i = 0; i &lt; length; i++) {
      const task = document.createElement("div");
      task.setAttribute("id", "stats-task");
      task.innerHTML = completedTasks[i].task;
      const completedTaskPomo = document.createElement("div");
      completedTaskPomo.setAttribute("id", "stats-pomo");
      completedTaskPomo.innerHTML = completedTasks[i].pomo;
      document.getElementById("completed-tasks").appendChild(task);
      document.getElementById("completed-tasks").appendChild(completedTaskPomo);
    }
  }

  if (!window.localStorage.getItem("completePomos")) {
    window.localStorage.setItem("completePomos", 0);
  } else {
    const numPomos = window.localStorage.getItem("completePomos");
    document.getElementById("completePomos").innerHTML =
      "Completed Pomodoros: " + numPomos;
  }

  document.getElementById("clear-btn").addEventListener("click", () => {
    window.localStorage.setItem("completed", "[]");
    window.localStorage.setItem("completePomos", 0);
    document.getElementById("completePomos").innerHTML =
      "Completed Pomodoros: 0";
    while (document.getElementById("completed-tasks").firstChild) {
      document
        .getElementById("completed-tasks")
        .removeChild(document.getElementById("completed-tasks").firstChild);
    }
  });
});

/**
 * select task or start timer
 */
export function isTaskSelected() {
  const task = document.getElementById("current-task").innerHTML;
  const prompt = document.getElementById("select-task");
  if (task === "Current Task: None") {
    prompt.style.display = "block";
    return false;
  } else {
    // function to start timer
    prompt.style.display = "none";
    return true;
  }
}
/**
 * store incomplete tasks
 */

export function selectTask(el) {
  if (canChangeTask()) {
    document.getElementById("current-task").innerHTML =
      "Current Task: " + el.innerHTML;
    currentTask = el;
    const currentPomo = currentTask.nextElementSibling.nextElementSibling.value;
    if (initialPomo &lt; currentPomo) {
      initialPomo = currentPomo;
    }
  }
}

let initialPomo = 0;

/**
 * call when timer done
 */
export function completedTask() {
  // pomo is the element representing the number of pomos remaining for the task
  const pomo = currentTask.nextElementSibling.nextElementSibling;

  // If the task is completed
  if (pomo.value &lt; 2) {
    const tasks = JSON.parse(window.localStorage.getItem("completed"));
    const task = {
      task: currentTask.innerHTML,
      pomo: pomo.value,
    };
    tasks.push(task);
    window.localStorage.setItem("completed", JSON.stringify(tasks));

    const numPomos = window.localStorage.getItem("completePomos");
    const disPomos = parseInt(numPomos) + parseInt(pomo.value);
    document.getElementById("completePomos").innerHTML =
      "Completed Pomodoros: " + disPomos;
    window.localStorage.setItem("completePomos", disPomos);

    // remove is the delete button
    const remove = pomo.nextElementSibling.nextElementSibling;
    remove.click();

    // Add it to the completed task list
    const completedTask = document.createElement("div");
    completedTask.setAttribute("id", "stats-task");
    completedTask.innerHTML = currentTask.innerHTML;
    const completedTaskPomo = document.createElement("div");
    completedTaskPomo.setAttribute("id", "stats-pomo");
    completedTaskPomo.innerHTML = initialPomo;
    document.getElementById("completed-tasks").appendChild(completedTask);
    document.getElementById("completed-tasks").appendChild(completedTaskPomo);

    // Resetting
    currentTask = null;
    initialPomo = 0;
  }
  // If the task is not yet completed
  else {
    // The user has made progress on the current task, so the number of pomo sessions remaining is decremented
    pomo.value -= 1;

    // Updating the number of pomos remaining in local storage
    const array = pomo.getRootNode().host.parentNode.children;
    const index = [].indexOf.call(array, pomo.getRootNode().host) - 1;
    const storedTasks = JSON.parse(window.localStorage.getItem("tasks"));
    storedTasks.splice(index, 1, {
      taskName: currentTask.textContent,
      pomoNum: pomo.value,
    });
    window.localStorage.setItem("tasks", JSON.stringify(storedTasks));
  }
}
</code></pre>
        </article>
    </section>




</div>

<nav>
    <h2><a href="index.html">Home</a></h2><h3>Global</h3><ul><li><a href="global.html#addTask">addTask</a></li><li><a href="global.html#canChangeTask">canChangeTask</a></li><li><a href="global.html#clearList">clearList</a></li><li><a href="global.html#completedTask">completedTask</a></li><li><a href="global.html#decrement">decrement</a></li><li><a href="global.html#increment">increment</a></li><li><a href="global.html#isTaskSelected">isTaskSelected</a></li><li><a href="global.html#minuteChange">minuteChange</a></li><li><a href="global.html#resetButton">resetButton</a></li><li><a href="global.html#resetPomos">resetPomos</a></li><li><a href="global.html#scrollFunction">scrollFunction</a></li><li><a href="global.html#secondChange">secondChange</a></li><li><a href="global.html#selectTask">selectTask</a></li><li><a href="global.html#sound">sound</a></li><li><a href="global.html#startButton">startButton</a></li><li><a href="global.html#stopButton">stopButton</a></li><li><a href="global.html#timeAdvance">timeAdvance</a></li></ul>
</nav>

<br class="clear">

<footer>
    Documentation generated by <a href="https://github.com/jsdoc/jsdoc">JSDoc 3.6.6</a> on Wed Mar 17 2021 17:02:25 GMT-0700 (Pacific Daylight Time)
</footer>

<script> prettyPrint(); </script>
<script src="scripts/linenumber.js"> </script>
</body>
</html>
