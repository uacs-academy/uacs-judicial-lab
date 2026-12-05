# UACS Algorithmic Evidence Lab website

Source for the Lab website of the Ukrainian Academy of Cybersecurity, to be served at **lab.uacs.academy** via GitHub Pages.

## How to contribute

1. Create a branch from `main`.
2. Commit your changes and open a pull request into `main`.
3. The Lab owner reviews and approves it. Direct pushes to `main` are blocked, and merging needs owner approval.
4. Once merged, GitHub Pages publishes the site automatically from the root of `main`.

## Structure

- `index.html` — temporary placeholder page; replace with the real site.
- `.nojekyll` — serve files as-is (no Jekyll processing). Remove it if you choose to build with Jekyll.
- Plain static HTML/CSS/JS is preferred. If you use a static site generator, publish via a GitHub Actions workflow and discuss it in a pull request first.

The custom domain (`CNAME` file) will be added once the DNS record for lab.uacs.academy is in place.
