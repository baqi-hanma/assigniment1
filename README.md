/* ==========================================
   JAVASCRIPT ASSIGNMENT
   CHAPTERS 40–60
   ========================================== */


/* ==========================================
   TASK 40: SWITCH STATEMENTS
   Restaurant Menu
   ========================================== */

function checkFoodPrice() {
    let choice = Number(prompt(
        "Select Food:\n1. Burger\n2. Pizza\n3. Biryani\n4. Sandwich"
    ));

    let price;

    switch (choice) {
        case 1:
            price = 500;
            break;
        case 2:
            price = 1200;
            break;
        case 3:
            price = 300;
            break;
        case 4:
            price = 400;
            break;
        default:
            alert("Invalid Selection!");
            return;
    }

    alert("Food Price: Rs. " + price);
}


/* ==========================================
   TASK 41: WHILE LOOP
   Print 1 to 20
   ========================================== */

function printNumbers() {
    let i = 1;

    while (i <= 20) {
        console.log(i);
        i++;
    }
}


/* ==========================================
   TASK 42: DO WHILE LOOP
   Password Program
   ========================================== */

function checkPassword() {
    let password;

    do {
        password = prompt("Enter Password:");
    } while (password !== "12345");

    alert("Correct Password!");
}


/* ==========================================
   TASK 43: EXTERNAL JAVASCRIPT
   ========================================== */

console.log("Welcome to JavaScript Assignment!");

/*
HTML:
<script src="script.js" defer></script>
*/


/* ==========================================
   TASK 44: LINK EVENT
   ========================================== */

const customLink = document.getElementById("customLink");

if (customLink) {
    customLink.addEventListener("click", function(event) {
        event.preventDefault();
        alert("Link Clicked Successfully!");
    });
}


/* ==========================================
   TASK 45: BUTTON EVENT
   ========================================== */

const changeButton = document.getElementById("changeButton");

if (changeButton) {
    changeButton.addEventListener("click", function() {
        document.getElementById("myParagraph").textContent =
            "Paragraph text has been changed!";
    });
}


/* ==========================================
   MINI ASSIGNMENT A
   RESTAURANT ORDERING SYSTEM
   ========================================== */

const foodMenu = {
    1: { name: "Burger", price: 500 },
    2: { name: "Pizza", price: 1200 },
    3: { name: "Biryani", price: 300 },
    4: { name: "Sandwich", price: 400 }
};

let restaurantOrders = [];

function addRestaurantOrder() {
    let choice = Number(
        document.getElementById("foodChoice").value
    );

    let selectedFood;

    switch (choice) {
        case 1:
            selectedFood = foodMenu[1];
            break;
        case 2:
            selectedFood = foodMenu[2];
            break;
        case 3:
            selectedFood = foodMenu[3];
            break;
        case 4:
            selectedFood = foodMenu[4];
            break;
        default:
            alert("Invalid Food Selection!");
            return;
    }

    restaurantOrders.push(selectedFood);

    alert(selectedFood.name + " Added to Order!");
}

function showRestaurantOrder() {
    let summary = "";
    let total = 0;
    let i = 0;

    while (i < restaurantOrders.length) {
        summary += restaurantOrders[i].name +
            " - Rs. " + restaurantOrders[i].price + "\n";

        total += restaurantOrders[i].price;
        i++;
    }

    summary += "\nTotal Bill: Rs. " + total;

    document.getElementById("orderSummary").textContent =
        summary;
}


/* ==========================================
   TASK 46: MOUSE EVENTS
   ========================================== */

const mouseBox = document.getElementById("mouseBox");

if (mouseBox) {
    mouseBox.addEventListener("mouseover", function() {
        mouseBox.style.backgroundColor = "lightblue";
    });

    mouseBox.addEventListener("mouseout", function() {
        mouseBox.style.backgroundColor = "lightgray";
    });
}


/* ==========================================
   TASK 47: LIVE INPUT
   ========================================== */

const liveInput = document.getElementById("liveInput");

if (liveInput) {
    liveInput.addEventListener("input", function() {
        document.getElementById("liveOutput").textContent =
            liveInput.value;
    });
}


/* ==========================================
   TASK 48: FOCUS AND BLUR EVENTS
   ========================================== */

const focusInput = document.getElementById("focusInput");

if (focusInput) {
    focusInput.addEventListener("focus", function() {
        focusInput.style.border = "2px solid green";
    });

    focusInput.addEventListener("blur", function() {
        if (focusInput.value.trim() === "") {
            document.getElementById("errorMessage").textContent =
                "This field cannot be empty!";
        } else {
            document.getElementById("errorMessage").textContent =
                "";
        }
    });
}


/* ==========================================
   TASK 49: READING FIELD VALUES
   REGISTRATION FORM
   ========================================== */

const registrationForm =
    document.getElementById("registrationForm");

if (registrationForm) {
    registrationForm.addEventListener("submit", function(event) {
        event.preventDefault();

        let name = document.getElementById("regName").value;
        let email = document.getElementById("regEmail").value;
        let password = document.getElementById("regPassword").value;

        document.getElementById("registrationOutput").textContent =
            "Name: " + name +
            "\nEmail: " + email +
            "\nPassword: " + password;
    });
}


/* ==========================================
   TASK 50: SETTING FIELD VALUES
   ========================================== */

function updateProfile() {
    document.getElementById("profileName").value =
        "Ali Ahmed";
}


/* ==========================================
   MINI ASSIGNMENT B
   INTERACTIVE REGISTRATION FORM
   ========================================== */

const miniName = document.getElementById("miniName");
const miniEmail = document.getElementById("miniEmail");
const miniPassword = document.getElementById("miniPassword");

if (miniName) {
    miniName.addEventListener("input", function() {
        document.getElementById("namePreview").textContent =
            miniName.value;
    });
}

function validateField(input, errorId) {
    if (!input) return;

    input.addEventListener("focus", function() {
        input.style.border = "2px solid green";
    });

    input.addEventListener("blur", function() {
        if (input.value.trim() === "") {
            input.style.border = "2px solid red";
            document.getElementById(errorId).textContent =
                "This field is required!";
        } else {
            input.style.border = "2px solid green";
            document.getElementById(errorId).textContent = "";
        }
    });
}

validateField(miniName, "nameError");
validateField(miniEmail, "emailError");
validateField(miniPassword, "passwordError");

const miniForm = document.getElementById("miniForm");

if (miniForm) {
    miniForm.addEventListener("submit", function(event) {
        event.preventDefault();

        document.getElementById("miniSummary").textContent =
            "Name: " + miniName.value +
            "\nEmail: " + miniEmail.value +
            "\nPassword: " + miniPassword.value;
    });

    miniForm.addEventListener("reset", function() {
        document.getElementById("namePreview").textContent = "";
        document.getElementById("miniSummary").textContent = "";
    });
}


/* ==========================================
   TASK 51: READING AND SETTING PARAGRAPH
   ========================================== */

function updateParagraph() {
    let paragraph = document.getElementById("paragraph51");

    console.log("Old Text:", paragraph.textContent);

    paragraph.textContent = "This is the updated paragraph!";
}


/* ==========================================
   TASK 52: MULTIPLE PARAGRAPHS
   ========================================== */

function updateSpecificParagraph() {
    let paragraphs = document.getElementsByClassName("myPara");

    console.log("Total Paragraphs:", paragraphs.length);

    if (paragraphs.length > 1) {
        console.log(paragraphs[1].textContent);

        paragraphs[1].textContent =
            "Second paragraph has been updated!";
    }
}


/* ==========================================
   TASK 53: THE DOM
   ========================================== */

function accessDOM() {
    let heading = document.getElementById("mainHeading");

    console.log("Heading:", heading.textContent);

    let paragraphs = document.getElementsByTagName("p");

    console.log("Total Paragraphs:", paragraphs.length);

    for (let i = 0; i < paragraphs.length; i++) {
        console.log(paragraphs[i].textContent);
    }
}


/* ==========================================
   TASK 54: FINDING CHILDREN
   ========================================== */

function showChildren() {
    let parent = document.getElementById("parentBox");

    let children = parent.children;

    for (let i = 0; i < children.length; i++) {
        console.log(children[i].textContent);
    }
}


/* ==========================================
   TASK 55: FINDING SIBLINGS
   ========================================== */

function showSiblings() {
    let item = document.getElementById("item2");

    console.log("Previous Sibling:",
        item.previousSibling.textContent);

    console.log("Next Sibling:",
        item.nextSibling.textContent);

    console.log("Previous Element:",
        item.previousElementSibling?.textContent);

    console.log("Next Element:",
        item.nextElementSibling?.textContent);
}


/* ==========================================
   MINI ASSIGNMENT C
   DYNAMIC FAQ SECTION
   ========================================== */

const faqQuestions = document.querySelectorAll(".faq-question");

faqQuestions.forEach(function(question) {
    question.addEventListener("click", function() {
        let answer = question.nextElementSibling;

        if (answer) {
            answer.style.display =
                answer.style.display === "block" ? "none" : "block";
        }

        console.log("Parent:", question.parentElement);
        console.log("Next Sibling:", question.nextElementSibling);
    });
});


/* ==========================================
   TASK 56: FINDING PARENTS
   ========================================== */

function findParents() {
    let paragraph = document.getElementById("nestedPara");

    let parent = paragraph.parentElement;
    let grandParent = parent.parentElement;

    console.log("Parent Element:", parent);
    console.log("Grandparent Element:", grandParent);
}


/* ==========================================
   TASK 57: PRODUCT CARD
   ========================================== */

const productButtons =
    document.querySelectorAll(".product-button");

productButtons.forEach(function(button) {
    button.addEventListener("click", function() {
        let card = button.parentElement;

        let title = card.querySelector(".product-title").textContent;
        let price = card.querySelector(".product-price").textContent;

        document.getElementById("productOutput").textContent =
            "Product: " + title + "\nPrice: " + price;
    });
});


/* ==========================================
   TASK 58: FIRST CHILD AND LAST CHILD
   ========================================== */

function checkChildNodes() {
    let list = document.getElementById("myList");

    console.log("First Child:", list.firstChild);
    console.log("Last Child:", list.lastChild);

    console.log("First Element Child:",
        list.firstElementChild);

    console.log("Last Element Child:",
        list.lastElementChild);

    console.log("All Child Nodes:", list.childNodes);

    console.log("Element Children:", list.children);
}


/* ==========================================
   TASK 59: NAVIGATION SIBLINGS
   ========================================== */

const navItems = document.querySelectorAll(".nav-item");

navItems.forEach(function(item) {
    item.addEventListener("click", function() {

        navItems.forEach(function(nav) {
            nav.style.backgroundColor = "";
            nav.style.color = "";
        });

        item.style.backgroundColor = "blue";
        item.style.color = "white";

        console.log("Previous:",
            item.previousElementSibling?.textContent);

        console.log("Next:",
            item.nextElementSibling?.textContent);
    });
});


/* ==========================================
   TASK 60: DOM SUMMARY PRACTICE
   ========================================== */

function updateDOMElements() {
    let parent = document.getElementById("summaryParent");

    let child = parent.querySelector(".summaryChild");

    let sibling = child.nextElementSibling;

    child.textContent = "Child Text Updated!";

    if (sibling) {
        sibling.textContent = "Sibling Text Updated!";
    }

    console.log("Parent:", parent.textContent);
    console.log("Child:", child.textContent);
    console.log("Sibling:", sibling?.textContent);
}


/* ==========================================
   MINI ASSIGNMENT D
   DYNAMIC PRODUCT LISTING & CART
   ========================================== */

let cart = [];

const addCartButtons =
    document.querySelectorAll(".add-cart");

addCartButtons.forEach(function(button) {

    button.addEventListener("click", function() {

        // Finding Parent
        let productCard = button.parentElement;

        // Finding Children
        let productName =
            productCard.querySelector(".product-name").textContent;

        let productPrice =
            productCard.querySelector(".product-price").textContent;

        // Finding Sibling
        let nextSibling = button.previousElementSibling;

        console.log("Product Name:", productName);
        console.log("Product Price:", productPrice);
        console.log("Sibling:", nextSibling?.textContent);

        // Adding Product to Cart
        cart.push({
            name: productName,
            price: productPrice
        });

        // Display Cart Summary
        let cartOutput = document.getElementById("cartSummary");

        cartOutput.textContent = "";

        cart.forEach(function(product, index) {
            cartOutput.textContent +=
                (index + 1) + ". " +
                product.name + " - " +
                product.price + "\n";
        });

        alert(productName + " Added to Cart!");
    });
});