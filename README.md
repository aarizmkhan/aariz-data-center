# Home Data Center

A student-built lab of small computers, documented from the first boot. The website is built from this repository by GitHub Pages.

## Publish it

1. Sign in to GitHub with Aariz's account and create a **public** repository named `home-data-center`. Don't add a README.
2. Choose **uploading an existing file**, then drag in everything from inside this folder, including the `_data`, `_layouts`, `_posts` and `assets` folders. Commit.
3. Open **Settings > Pages**. Under **Build and deployment**, choose **Deploy from a branch**, then `main` and `/ (root)`. Save.
4. After a few minutes the site is at `https://USERNAME.github.io/home-data-center/`.

## Update it

| To change | Edit |
|---|---|
| Node status, memory, disk or job | `_data/nodes.yml` |
| A new journal entry | add `_posts/YYYY-MM-DD-short-title.md` |
| Problems and fixes | `problems.md` |
| Power and speed results | `measurements.md` |

Every journal entry starts with:

    ---
    title: Your title
    ---

## Keep these out of the repository

Everything here is public, and old versions stay visible in the history.

- Passwords, keys, tokens and Wi-Fi details
- The home's public IP address, and serial numbers
- Full name, school, street address, phone number, or photos that show them

## Journal entry template

    ---
    title: Short title
    ---
    **Phase:**

    ## What was done
    ## Not finished
    ## Approaches that didn't work
    ## Decisions (link DEC-xxx)
    ## Problems (link ISSUE-xxx)
    ## What I learned
    ## Next

Use the same IDs across pages: `ISSUE-xxx` in problems.md, `DEC-xxx` in decisions.md, `EXP-xxx` in measurements.md.
