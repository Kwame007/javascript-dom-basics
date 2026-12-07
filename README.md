# JavaScript DOM Basics: Item Lister

The practice project for our JavaScript DOM sessions.

| File / folder | What it is |
|---|---|
| `index.html` | The practice page ("Item Lister") |
| `style.css` | The styles for the page |
| `dom.js` | Where you write your JavaScript |
| `slides/` | The session slides (PDF) |

---

## 1. Get your own copy

You need a GitHub account. If you don't have one, sign up at [github.com](https://github.com) first.

1. At the top of this page, click **Use this template** → **Create a new repository**.
2. Choose your own account as the owner and name it `dom-item-lister`.
3. Set it to **Public** and click **Create repository**.

You now have your own copy of the starter files. Work in **your** repository, not this one.

---

## 2. Get it onto your computer

**First time using Git on this computer?** Tell Git who you are (once only):

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

On your new repository's page, click the green **Code** button and copy the HTTPS URL. Then, in a terminal:

```bash
git clone https://github.com/your-username/dom-item-lister.git
cd dom-item-lister
```

If Git asks you to sign in, follow the prompt in the browser.

---

## 3. Open the project

1. Open the `dom-item-lister` folder in VS Code (**File → Open Folder**).
2. Install the **Live Server** extension from the Extensions panel.
3. Right-click `index.html` and choose **Open with Live Server**.
4. Press **F12** and open the **Console** tab. You should see `dom.js is connected!`

---

## 4. Create a branch for the exercise

Open a terminal in VS Code (**Terminal → New Terminal**) and run:

```bash
git switch -c part-1-exercise
```

> If `git switch` isn't recognised, your Git is older. Use `git checkout -b part-1-exercise` instead.

Check you're on the new branch (the `*` marks your current branch):

```bash
git branch
#   main
# * part-1-exercise
```

Do all your exercise work on this branch. `main` keeps the clean starter files.

---

## 5. Part 1 exercise

Write all your code in `dom.js`. **Don't edit `index.html` or `style.css`.** Every task uses only what we covered in Part 1.

| # | Task | Topic |
|---|---|---|
| 1 | Log `document.URL` and the page's form (`document.forms[0]`) in the console. | Exploring `document` |
| 2 | Change the browser tab title to "My Shopping List". | Changing `document` properties |
| 3 | Change the header text to "My Shopping List". | `getElementById`, `textContent` |
| 4 | Give the header a navy background. | `style`, camelCase |
| 5 | Change the "Add Items" heading to "Add **new** items", with "new" in bold. | `innerHTML` |
| 6 | Set the header's `innerHTML` to `My List <span style="display:none">(secret)</span>`, then log its `textContent` and `innerText`. What's the difference, and why? | `textContent` vs `innerText` |
| 7 | Change the second list item to "Eggs". | `getElementsByClassName`, counting from 0 |
| 8 | Make every list item's text navy. | Looping over a collection |
| 9 | Log how many `li` elements are on the page. | `getElementsByTagName` |
| 10 | Put "e.g. Milk" in the text box and change the button text to "Add". | `querySelector`, attribute selectors |
| 11 | Make the last list item bold. | `querySelector`, `:last-child` |
| 12 | Stripe the list: odd items light grey. | `querySelectorAll`, `:nth-child`, `forEach` |
| 13 | **Bonus:** try `.forEach()` on the result of `getElementsByClassName`. What error do you get? Make it work. | HTMLCollection vs NodeList |

> Task 6 overwrites the header text from task 3. That's expected.

Write your answers to the questions in tasks 6 and 13 as comments in `dom.js`.

### Commit as you go

Commit after each group of tasks, so your history shows your progress:

```bash
git add dom.js
git commit -m "Tasks 1–4: explore document, change header"
```

Suggested commit points: after tasks **4**, **6**, **9**, **12**, and the **bonus**.

---

## 6. Submit your work

Push your branch to GitHub:

```bash
git push -u origin part-1-exercise
```

Then open a pull request:

1. Go to your repository on GitHub.
2. Click **Compare & pull request** (or **Pull requests → New pull request**).
3. Set **base** to `main` and **compare** to `part-1-exercise`.
4. Click **Create pull request**.

Send the pull request link to your facilitator. Don't merge it: we'll review it there.

Use the same steps for Parts 2 and 3 below, each on its own branch.

---

## 7. Part 2 exercise: traversing and creating elements

### Start a new branch from `main`

Commit any unfinished Part 1 work first, then start Part 2 from the clean starter files:

```bash
git switch main
git switch -c part-2-exercise
```

Write all your code in `dom.js`. **Don't edit `index.html` or `style.css`.** Start with `const itemList = document.querySelector('#items');` and use traversal to reach other elements. Only select something new when the task says so.

| # | Task | Topic |
|---|---|---|
| 1 | Log the parent of `itemList`. | `parentElement` |
| 2 | Log `itemList.childNodes.length` and `itemList.children.length`. Why are they different? | Text nodes vs elements |
| 3 | From `itemList`, change the first item to "Milk". | `firstElementChild` |
| 4 | From `itemList`, change the last item to "Bread". | `lastElementChild` |
| 5 | From `itemList`, give the third item a yellow background. | `children[i]`, counting from 0 |
| 6 | From `itemList`, make the "Items" heading green. | `previousElementSibling` |
| 7 | Log `itemList.nextElementSibling`. What do you get, and why? Then write code that only colours it red **if** it exists. | `null` checks |
| 8 | Starting from `itemList`, climb **two** levels up and give that element a light grey background. | Chaining `parentElement` |
| 9 | Select the form. From it, change the "Add Items" heading to "Add a new item". | Siblings from another element |
| 10 | Create a new `li` with the class `list-group-item` and the text "Butter", and add it to the end of the list. | `createElement`, `appendChild` |
| 11 | Create a `div` with the id `hello`, the title attribute "Hello Div", and the text "Hello World". Make its font size 30px and insert it in the header, just before the `h1`. | `setAttribute`, `insertBefore` |
| 12 | Create a `p` saying "Welcome!" and put it at the very top of `div#main`, before the "Add Items" heading. | Inserting at the start |
| 13 | **Bonus:** loop over `itemList.children` and number each item: "1. Milk", "2. item 2"… | Looping over `children` |

Write your answers to the questions in tasks 2 and 7 as comments in `dom.js`.

Suggested commit points: after tasks **2**, **5**, **9**, **12**, and the **bonus**.

### Submit

```bash
git push -u origin part-2-exercise
```

Open a pull request with **base** `main` and **compare** `part-2-exercise` (same steps as in section 6), and send the link to your facilitator.

---

## 8. Part 3 exercise: events

### Start a new branch and add the practice elements

```bash
git switch main
git switch -c part-3-exercise
```

This time you **do** edit `index.html`, once, to add the elements we used in Part 3:

```html
<!-- 1. Inside the form, between the text box and the Submit button -->
<select>
  <option>1</option>
  <option>2</option>
  <option>3</option>
</select>

<!-- 2. Just after the closing </ul> -->
<button id="button" class="btn">Click Here</button>
<div id="box" style="width:400px; height:200px; background:lightgray">
  <h3>Hello</h3>
</div>
<div id="output"></div>
```

Check the page shows a dropdown, a Click Here button and a grey box, then commit:

```bash
git add index.html
git commit -m "Add practice elements for Part 3"
```

Everything else goes in `dom.js`. Use `addEventListener` for every task (no `onclick` in the HTML).

| # | Task | Topic |
|---|---|---|
| 1 | Clicking the button logs "Button clicked!". | `addEventListener`, `'click'` |
| 2 | Rewrite task 1 with a **named** function called `buttonClick`. Why do you write `buttonClick` and not `buttonClick()` when adding the listener? | Named functions |
| 3 | Update `buttonClick` so each click shows the button's id inside `#output`. | Event object, `e.target` |
| 4 | If Shift is held while clicking, show "Shift!" in `#output` instead. | `e.shiftKey` |
| 5 | Double-clicking the header title changes it to "You double-clicked me!". | `'dblclick'` |
| 6 | The box turns navy when the mouse enters it and back to light grey when it leaves. | `'mouseenter'`, `'mouseleave'` |
| 7 | While the mouse moves over the box, show its position in `#output`, like "X: 120, Y: 45". | `'mousemove'`, `e.offsetX`, `e.offsetY` |
| 8 | Show the text box's value live in `#output` as you type. | `'input'`, `e.target.value` |
| 9 | Give the text box a yellow background while it's active, and remove it when you leave the box. | `'focus'`, `'blur'` |
| 10 | When a new option is picked in the dropdown, log the chosen value. | `'change'` |
| 11 | When the form is submitted, stop the page reloading and log the text box value and the dropdown value. | `'submit'`, `e.preventDefault()` |
| 12 | **Bonus:** on submit, add the text box value to the list as a new item, then clear the text box. Do nothing if the box is empty. | Events + `createElement` |

> Tasks 3, 7 and 8 all write to `#output`, so each one replaces what the last one showed. That's expected.

Write your answer to the question in task 2 as a comment in `dom.js`.

Suggested commit points: after tasks **4**, **7**, **9**, **11**, and the **bonus**.

### Submit

```bash
git push -u origin part-3-exercise
```

Open a pull request with **base** `main` and **compare** `part-3-exercise`, and send the link to your facilitator.
