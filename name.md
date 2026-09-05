---
marp: true
theme: dream
_class: lead
paginate: false
backgroundColor: #fff
backgroundImage: url('template/dream_bg.png')
---

# Title

## Subtitle

Some text and a picture

![height:300px](images/chaos_order.png)

<div class="main-name">
Bart Dorlandt
</div>

---

## Intro talk / opening story 💭

> "A proper system, a source of records, modelled, validated, easy to use, API friendly..."

- No more "what value should this field be?"
- One source of records with trustworthy data.
- Data generated instead of manually crafted or copied.

*It is going to be beautiful.*

<!--
Provide the situation
-->

---
<div class="logo-position">

![w:450px](template/dream_logo_r_bg.png)

</div>

## Bart Dorlandt

- Freelance Network Automation Solution Architect
- Lives by: __*There must be a better way*__
- Organizer of NLNAM
- Co-organizer of PyUtrecht
- Advisory board member of Network Automation Forum (NAF)


<!--
Hi, I'm Bart.
I've been in networking all my career and I've been in automation half of my career.

What you need to know about me: I live by the phrase "There must be a better way"

-->
---

<!-- _class: lead -->

## *Say no more*

![bg left:50%](images/say_no_more.png)

<!--
-->

---


## Title

- bullets

> Note text

<!--  -->
---

## Meet "Freedom Data"

```json
[
    "one_of_many_containers": {
        "some": "code"
    }
]
```

> "It works, don't touch it."

<!--
-->
---


## Side to side example

<div class="container">
<div class="col">

```python
from pydantic import BaseModel

user = {
    "name": "Bart Dorlandt",
    "age": 25,
    "location": "The Netherlands",
}
```

</div>
<div class="col">

```python
class User(BaseModel):
    name: str
    age: int
    location: str

u = User(**user)
```
</div>
</div>

```python
print(u)
>>> name='Bart Dorlandt' age=25 location='The Netherlands'
```
<!-- Some wishful thinking here -->

---

## Table example

Not everyone works the same way:

| Team A        | Team B             |
| ------------- | ------------------ |
| Loves git     | "What's a branch?" |
| Python fluent | Uses Excel         |
| CI/CD native  | Manual deploy      |
| Rebase expert | Rebase FML         |

<!--
-->

---

## Q&A

**Thank you.**

- Bart Dorlandt
- https://linkedin.com/in/bartdorlandt/
- https://dreamnetworking.nl/
- https://github.com/bartdorlandt/
- https://net-auto.nl/

<div class="bottom-right">

![w:220px](template/qr_bart_linkedin.png)

</div>
