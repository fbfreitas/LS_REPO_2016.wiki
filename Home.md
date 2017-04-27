## Steps to reproduce in the phase 2 demonstration

1. Clone the group repo to a new folder.
2. Checkout the phase 2 tag (`0.2.*` tag).
3. Use gradle to clean and build the project.
4. Use gradle to clean and build the project again.
5. Run `OPTIONS` command directly from the console (not from inside the application). Ensure the application ends after showing the available commands.
6. List courses directly from the console. Ensure the application ends after showing an empty list.
7. Start the application without any parameters and execute the following commands from inside the application.
8. Create two Teachers.
9. Create two courses LS and MPD.
10. List courses.
11. Add two classes to LS and one to MPD
12. List all classes in `application/json`
13. List all courses, for each one of the following formats:
* `text/plain` - output directly to the console.
* `text/html` - output to a file and viewed with a browser
* `application/json` - output to a file.
14. Create the programme LEIC with 6 semesters 
15. Add LS course to LEIC programme as mandatory and MPD as optional
16. Try to add PG course to LEIC programme
17. List programmes in `application/json`
18. Show the detailed information about the LEIC programme in `application/json`
19. Create five students
20. List all students in `application/json`
21. Add five students to LS
22. List all students of LS order by increasing student number.
23. List all students using the `text/html` format and paging parameters top=2 and skip=1
24. List all students using the `text/html` format using a page of length 2, going through all the pages
25. Exit the application.
