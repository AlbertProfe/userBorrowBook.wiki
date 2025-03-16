# Tests at Book entity unidirectional from Borrow

## testFindByPublicationDateBeforeAndAvailable

### **Given**

> The test sets up a scenario to verify the behavior of the `findByPublicationDateBeforeAndAvailable` method in the `bookRepository`. 

A cutoff date of January 1, 2000, and an availability flag set to `true` are provided as input criteria. The goal is to find books published before the cutoff date that are marked as available.

### **When**

The method `findByPublicationDateBeforeAndAvailable` is called with the specified cutoff date and availability flag. The result is a list of books matching the criteria, which is then stored in the `foundBooks` variable.

### **Then**
 
Assertions confirm that the list is not null and contains exactly **14 book**s. 

The test verifies that all expected book IDs are present and checks specific details for one book, "Pride and Prejudice," ensuring its title, publication date, and availability status match expectations. The test logs success after all validations pass.



```java
@Test
void testFindByPublicationDateBeforeAndAvailable() {
	logger.info("Starting testFindByPublicationDateBeforeAndAvailable");

	// Given
	LocalDate cutoffDate = LocalDate.of(2000, 1, 1);
	boolean available = true;

	// When
	List<Book> foundBooks = bookRepository.findByPublicationDateBeforeAndAvailable(cutoffDate, available);

	// Then
	assertNotNull(foundBooks, "Found books list should not be null");
	logger.info("Found {} books published before 2000 and available", foundBooks.size());
	assertEquals(14, foundBooks.size(), "Should find 14 books published before 2000 and available");

	// Verify specific books are present
	List<String> expectedBookIds = Arrays.asList("B001", "B002", "B003", "B004", "B005", "B006", "B007", "B008", "B009", "B010", "B011", "B012", "B013", "B014");

	List<String> actualBookIds = foundBooks.stream()
		.map(Book::getId)
		.collect(Collectors.toList());

	assertTrue(actualBookIds.containsAll(expectedBookIds), "All expected books should be in the results");
	logger.info("Verified all expected books are in the results");

	// Optional: You can add more detailed checks for individual books if needed
	Book prideAndPrejudice = foundBooks.stream()
		.filter(book -> book.getId().equals("B003"))
		.findFirst().orElse(null);
	assertNotNull(prideAndPrejudice, "Pride and Prejudice should be found");
	assertEquals("Pride and Prejudice", prideAndPrejudice.getTitle());
	assertEquals(LocalDate.of(1813, 1, 28), prideAndPrejudice.getPublicationDate());
	assertTrue(prideAndPrejudice.isAvailable());

	logger.info("testFindByPublicationDateBeforeAndAvailable completed successfully");
}
```

