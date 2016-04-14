If you want to suggest a new section, you can add a new include.

Each entry in the `includes` list at the top of `index.md` refers to a file in the `includes` directory, like this:

    includes:
      - databases

Will append the content of `includes/databases.md` to the end of `index.md`.
The order of the includes in the `index.html.md` is the order rendered.