# Gmail Sweeper

Google App Script that will automatically clean your inbox!

## Setup

Create a script called `constants.js` with the following content:

```js
const SPREADSHEET_ID = ""; // ID of spreadsheet, should be https://docs.google.com/spreadsheets/d/<ID_HERE>/edit
const SHEET_NAME = "" // Name of the sheet within spreadsheet
```

The values above are filled in based on a spreadsheet you will need to make. The spreadsheet is very simple and will contain 2 sheets. The first sheet is the main sheet (`SHEET_NAME` above) and follows the format shown below:

| One Day | Three Days | Seven Days | One Month |
|---------|------------|------------|-----------|
| query 1 | query 2    | query 3    | query 4   |
| etc     |            |            |           |

Note that the headers don't matter but it's important that query entries start on row 2 and the four columns are columns A-D. Query entries also do not have to be consecutive (there can be gaps in the column). The format of the queries is the [Gmail query format](https://support.google.com/mail/answer/7190?hl=en&co=GENIE.Platform%3DAndroid), which can be easily created with the ["Show Search Options"](https://support.google.com/mail/answer/6579?hl=en) on the search bar (used to create filters).

> "One Day" means emails that are **more than** 1 day old are deleted. The same applies to the other queries. This can be modified in `sweep.js` relatively easily to include other limits.

The second sheet (`LOG_SHEET_NAME`) is purely for logging purposes. This sheet's rows are appended, so the data will get added to the bottom. The log does not tolerate empty rows, so ensure you do not have empty rows. The table is as follows:

| Date     | Sender email      | Subject |
|----------|-------------------|---------|
| 1/1/2000 | Email \<a@a.com\> | Text    |

You technically don't need table headers either, but they are nice to have.

## Execution

You need to have [clasp](https://github.com/google/clasp) installed (`npm install -g @google/clasp`) to use the cli. Perform the following steps in this directory:

```bash
clasp login
clasp create-script --type standalone
clasp push
```

This will create an empty app script and push the code to that script. To run the script, you will need to open the script in the browser (you can use `clasp open-script`).

You will need to run `createTrigger` first to ensure that the trigger for the script to run nightly will be created. You can change the time of the trigger in the createTrigger function.

Now your script is ready to be automatically run! You can manually run the `sweep` function to make sure everything works. It's probably a good idea if you have a lot of emails that will be caught by your query as it'll take a long time with lots of emails!

> There is a `INBOX_ONLY` constant at the top of `sweep.js`. Set this to false to sweep your ENTIRE email instead of only your inbox. This may be helpful to set to false for a one-time cleanup when manually running `sweep`, but generally you only want to touch the inbox in case there are important files you want to keep!
