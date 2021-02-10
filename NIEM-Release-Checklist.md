
The following is a checklist for steps to take when updating the niem.github.io site for a new NIEM release draft or published release.

## New release draft published

> For example, update the site for the NIEM-5.0beta1 draft

The site should already include some basic information about the next NIEM release draft.  

**Update `_data/release.yml`** with the new draft information and feedback due date.  

- *Information in YAML, JSON, or CSV files in the _data folder can be easily reused across the site*
- This will update the release information on the home page banner and the draft links on the niem-releases page.
- Fields in this YAML file include:
  - `tag` - The actual [NIEM-Releases GitHub tag](https://github.com/NIEM/NIEM-Releases/tags) for the draft (e.g., "niem-5.0" or "niem-5.0rc1") 
    - *This has to exactly match the real tag so we don't have broken links to the schemas, readme, and zip file*
  - `label` - A short label for the draft (e.g., "NIEM 5.0" or "NIEM 5.0-rc1")
  - `description` - A spelled-out version of the label (e.g., "NIEM 5.0" or "NIEM 5.0 release candidate 1")
  - `feedbackDue` - A date by which feedback for the draft is requested (e.g., "Tuesday, October 26, 2020")  

**Check the NIEM Releases landing page** at `niem_releases/index.md`

- Make sure the announcement at the top of the page is not commented out (after a final release is published, no new draft is available for review yet).  
  - The announcement pulls fields from the `_data/release.yaml` file, so should update appropriately.

- Check the draft row in the release info table.  Update manually as needed.  
  - Leave the link to the release.niem.gov site commented out; it won't be available until the final release.


## Update the home page announcement banner manually

> For example, the blue banner with "NIEM 5.0 is now available! See the NIEM-Releases page for details."

The home page banner is set to automatically pull the `description` field from the `_data/release.yaml` file.  After following the appropriate set of steps from above, no additional changes should typically be needed to update the banner for a standard draft or final NIEM release.  

However, to make or undo a custom change to the banner:

- Open `_includes/home.html`
- Edit the text at the top of the page under the `<div class="jumbotron front-jumbotron">` tag.

