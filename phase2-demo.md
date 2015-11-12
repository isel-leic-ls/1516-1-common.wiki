1. Clone the group repo to a new folder.
2. Checkout the phase 2 tag (`0.2.*` tag).
3. Use gradle to clean and build the project.
4. Use gradle to clean and build the project again.
5. Run `OPTIONS` command directly from the console (not from inside the application). Ensure the application ends after showing the available commands.
6. List boards directly from the console. Ensure the application ends after showing an empty list.
7. Start the application without any parameters and execute the following commands from inside the application.
8. Create a board name `ls`.
9. Try to create a board with the same name.
10. Create the lists `todo` and `done` in the `ls` board.
11. Create a `doing` list in the second position (between `todo` and `done`).
12. List all lists in the board.
13. Create two cards in the first list, named `c1` and `c2`.
14. Change the relative order of `c1` and `c2` in the first list, and show the first list.
15. Create one card in the last list, named  `c3`.
16. List all cards, for each one of the following formats: 
	* `text/plain` - output directly to the console.
	* `text/html` - output to a file and viewed with a browser.
	* `application/json` - output to a file.
17. Try to get information about a card that doesn't exist, using the `text/html` format and a file output.
18. Create tags named `feature` and `urgent`.
19. Associate the `feature` tag to the `c1` and `c2` cards.
20. Associate the `urgent` tag to the `c1` and `c2` cards.
21. Show the detailed information about the `c1` card, using `application/json`.
22. Move the `c1` card to the last list (`done` list).
23. Try to move the `c1` card to an inexistent list id.
24. List all cards in last list in `text/html` to a file.
25. Remove the association between the `c1` card and the `urgent` tag.
26. Show the detailed information about the `c1` card in `application/json`.
27. Exit the application.