Welcome to the userBorrowBook wiki!

# Tests at Borrow join-entity unidirectional

## testFindByUserAndIsReturned

```sql
SELECT *
FROM borrow
WHERE user_id = 'U001' AND is_returned = FALSE;
```
This SQL query will:
- SELECT *: Select all columns from the borrow table.
- FROM borrow: Specify the table to select from.
- WHERE user_id = 'U001': Filter the results to include only rows where the user_id column is equal to 'U001'.
- AND is_returned = FALSE: Further filter the results to include only rows where the is_returned column is equal to FALSE.

![2025-03-12_13-50](https://github.com/user-attachments/assets/e74d3c79-5ebd-484c-bedc-0cff9d4f4009)


be careful, this test will fail:

```bash
org.opentest4j.AssertionFailedError: Should find 2 returned borrows for user U001 ==> 
Expected :2
Actual   :3
```
