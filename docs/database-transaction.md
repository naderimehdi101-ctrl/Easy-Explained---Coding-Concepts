# Database Transactions

A database transaction groups multiple steps into one **"all-or-nothing"** action. Either every step works, or none of them happen.

## Real-World Analogy

A new member signs up at the gym front desk.

Signing up takes two steps: creating their login account, and creating their member card. The login account is created first—it works. One second later, creating the member card fails because the plan is invalid. Without a transaction, the person is stuck with a login account and no member card—a half-built, broken account.

## In Real Software

In a backend API, this is called a **Partial Failure**.

![Http Request_20261129_182218_0000.png](https://github.com/user-attachments/assets/5c97665e-0fb8-466f-a5c7-00ebea9bff9d)

When an action saves data to two tables in a row and the second step fails, the first step stays saved—leaving broken, half-finished data behind.

Common places this breaks real apps:

* **User Onboarding:** Creating a login account and a member profile at the same time.
* **Banking:** Taking money from one account and adding it to another.
* **Online Shopping:** Charging a card and reducing item stock at the same time.

## How a Transaction Works

### 1. Stage Changes First

![Http Request_20261129_182953_0000.png](https://github.com/user-attachments/assets/1a0f0c84-6b3d-4f5f-a1b9-7dbc70f5553f)

The database puts every change into a temporary holding area instead of saving it right away. Other users still see the old data until every step finishes.

### 2. Commit or Rollback

![Commit vs Rollback Diagram]

* **Commit (All steps work):** Everything in the holding area is saved permanently at once.
* **Rollback (Any step fails):** Everything in the holding area is thrown away, and the database goes back to how it looked before.
* **Pros:** Zero half-finished data across tables.
* **Cons:** Briefly locks the rows being changed, so transactions must stay fast.
