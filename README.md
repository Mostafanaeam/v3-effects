# Using `useEffect` to Fetch Pizza Data on Initial Render

---

## 1️⃣ What is `useEffect` and Why Do We Use It?

### English

`useEffect` is a React Hook that allows you to perform **side effects** in functional components.

A *side effect* is any action that:

* Talks to the outside world (API requests, subscriptions, timers)
* Should happen **after the component renders**, not during rendering

In this project, we use `useEffect` to:

* Render the UI first
* Then fetch pizza data from the API
* Update the component state once the data is ready

This prevents blocking the UI and avoids infinite render loops.

---

### عربي

`useEffect` هو Hook في React بيخلّيك تنفّذ **عمليات جانبية** (Side Effects) بعد ما الـ component يترسم.

الـ Side Effect هو أي حاجة:

* بتجيب داتا من API
* بتشتغل مع حاجات خارج React
* **مينفعش تتعمل جوه render مباشرة**

في المشروع ده استخدمناه علشان:

* نعرض الواجهة الأول
* وبعدها نجيب أنواع البيتزا من السيرفر
* ونحدّث الـ state لما الداتا تجهز

---

## 2️⃣ Updated `Order.jsx` Code

```jsx
import { useState, useEffect } from "react";
import Pizza from "./Pizza";

// feel free to change en-US / USD to your locale
const intl = new Intl.NumberFormat("en-US", {
  style: "currency",
  currency: "USD",
});

export default function Order() {
  const [pizzaType, setPizzaType] = useState("pepperoni");
  const [pizzaSize, setPizzaSize] = useState("M");
  const [pizzaTypes, setPizzaTypes] = useState([]);
  const [loading, setLoading] = useState(true);

  let price, selectedPizza;
  if (!loading) {
    selectedPizza = pizzaTypes.find((pizza) => pizzaType === pizza.id);
    price = intl.format(
      selectedPizza.sizes ? selectedPizza.sizes[pizzaSize] : ""
    );
  }

  useEffect(() => {
    fetchPizzaTypes();
  }, []);

  async function fetchPizzaTypes() {
    const pizzasRes = await fetch("/api/pizzas");
    const pizzasJson = await pizzasRes.json();
    setPizzaTypes(pizzasJson);
    setLoading(false);
  }

  return (
    <div className="order">
      <h2>Create Order</h2>
      <form>
        <div>
          <div>
            <label htmlFor="pizza-type">Pizza Type</label>
            <select
              onChange={(e) => setPizzaType(e.target.value)}
              name="pizza-type"
              value={pizzaType}
            >
              {pizzaTypes.map((pizza) => (
                <option key={pizza.id} value={pizza.id}>
                  {pizza.name}
                </option>
              ))}
            </select>
          </div>

          <div>
            <label htmlFor="pizza-size">Pizza Size</label>
            <div>
              <input
                checked={pizzaSize === "S"}
                onChange={(e) => setPizzaSize(e.target.value)}
                type="radio"
                name="pizza-size"
                value="S"
              /> Small
              <input
                checked={pizzaSize === "M"}
                onChange={(e) => setPizzaSize(e.target.value)}
                type="radio"
                name="pizza-size"
                value="M"
              /> Medium
              <input
                checked={pizzaSize === "L"}
                onChange={(e) => setPizzaSize(e.target.value)}
                type="radio"
                name="pizza-size"
                value="L"
              /> Large
            </div>
          </div>
        </div>

        {loading ? (
          <h3>LOADING…</h3>
        ) : (
          <div className="order-pizza">
            <Pizza
              name={selectedPizza.name}
              description={selectedPizza.description}
              image={selectedPizza.image}
            />
            <p>{price}</p>
          </div>
        )}
      </form>
    </div>
  );
}
```

---

## 3️⃣ Explanation of the Changes (Line by Line)

### 🔹 Importing `useEffect`

```js
import { useState, useEffect } from "react";
```

* أضفنا `useEffect` علشان ننفّذ كود **بعد أول render**
* استخدام API داخل render مباشرة ممنوع

---

### 🔹 Currency Formatter

```js
const intl = new Intl.NumberFormat(...)
```

* مسؤول عن تنسيق السعر
* اتكتب **برا component** علشان مايتعملوش إعادة إنشاء في كل render

---

### 🔹 New State Variables

```js
const [pizzaTypes, setPizzaTypes] = useState([]);
const [loading, setLoading] = useState(true);
```

* `pizzaTypes`: بتخزن الداتا الجاية من الـ API
* `loading`: flag علشان نتحكم في إظهار الـ UI

---

### 🔹 Derived State (Computed Data)

```js
let price, selectedPizza;
```

* دول مش `useState`
* بيتحسبوا بناءً على state موجود بالفعل
* React Best Practice: **Don’t store derived state**

---

### 🔹 useEffect Hook

```js
useEffect(() => {
  fetchPizzaTypes();
}, []);
```

* بيشتغل **مرة واحدة بس**
* السبب: الـ dependency array فاضية
* لو كانت فاضية → run on mount only
* ده يمنع infinite loop

---

### 🔹 Async Data Fetching

```js
async function fetchPizzaTypes() {
  const pizzasRes = await fetch("/api/pizzas");
  const pizzasJson = await pizzasRes.json();
  setPizzaTypes(pizzasJson);
  setLoading(false);
}
```

* ماينفعش نخلي function داخل `useEffect` نفسها async
* ففصلناها في function مستقلة
* بعد ما الداتا تيجي:

  * نحدّث state
  * نوقف loading

---

### 🔹 Rendering Dynamic Options

```jsx
{pizzaTypes.map((pizza) => (
  <option key={pizza.id} value={pizza.id}>
    {pizza.name}
  </option>
))}
```

* `key` مهم علشان React يعرف يفرّق بين العناصر
* استخدام `id` هو الاختيار الصح
* استخدام index غلط في 99% من الحالات

---

### 🔹 Conditional Rendering

```jsx
{loading ? <h3>LOADING…</h3> : <Pizza />}
```

* UI ما يظهرش داتا ناقصة
* loading state واضح
* تجربة مستخدم أحسن

---

## 4️⃣ Why This Approach Is Correct

* UI renders immediately
* Data fetching happens after render
* No infinite loops
* Clean separation of concerns
* Matches React mental model
* Ready for future tools like **TanStack Query**

