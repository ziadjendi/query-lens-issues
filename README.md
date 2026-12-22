<p align="center"><img src="images/icon.png" width="96" alt="Query Lens icon"></p>

# Query Lens: GraphQL, SQL and MongoDB in Code

Queries inside Kotlin, Java, TypeScript and JavaScript strings are as easy to read and edit as code: they get colors,
they can be formatted where they stand, and they open as clean text in a tab of their own.

This repository is the home of the extension: report problems, suggest ideas and ask questions here.
The source code is not public at the moment.

![A Kotlin file without and with Query Lens](images/screenshot-color.png)

## Color

Open a file, and the queries in it have colors. They are taken from your theme. Nothing has to be marked:

- **Marked queries** are always found: `@Query`, `@Aggregation`, `@Language("SQL")`, templates such as `` gql`…` `` and
  `` sql`…` ``, and comments such as `/* sql */` before a string.
- **Other strings** are only colored when the whole text reads as a real query. `"Select a book from the list"` stays
  normal text.

| Language | What is understood |
| --- | --- |
| **SQL** | Standard SQL, MySQL and PostgreSQL, and the JPQL of Spring Data and Hibernate |
| **GraphQL** | Queries, mutations, fragments and schemas |
| **MongoDB** | Filters and aggregation steps, with single quotes, names without quotes, and `?0` |

**Kotlin needs a Kotlin extension**, such as
[Kotlin by JetBrains](https://marketplace.visualstudio.com/items?itemName=JetBrains.kotlin-server). VS Code and Cursor do
not know the language on their own, and Query Lens then does nothing in `.kt` files. Java, TypeScript and JavaScript work
without anything else.

If the GraphQL extension already colors your `gql` templates, Query Lens leaves them to it.

## Format

Right-click in a query and choose **Format Query**, or run **Query Lens: Format All Queries in File** from the Command
Palette. One undo takes everything back.

![A query before and after Format Query](images/screenshot-format.png)

- A string that is split with `+` stays split, with one clause on each line.
- A query on one line stays there if it fits. A longer one is split.
- Values stay as they are: `${id}`, `" + TABLE + "`, `?0`, `:name` and `$1`.

Format All Queries in File also formats whole `.sql` and `.graphql` files. **Format Document** does the same, unless
another formatter that Query Lens knows is installed, such as Prettier for GraphQL. Then it stays with that one.

## Edit as clean text

Choose **Open Query Beside** in the right-click menu. The query opens without quotes, escapes and `+`. Save the tab, and
the query goes back into the string, written the way your language needs it.

![A Java string and the same query as clean text](images/screenshot-beside.png)

If the string in the code was changed in the meantime, nothing is overwritten, and you get a message.

## Safe

- Nothing changes unless you ask for it.
- After formatting, the old and the new query are compared. If anything but spacing, commas in GraphQL or the case of
  keywords is different, the query is left as it was.
- No network, no database, and nothing is measured.

## Settings

| Setting | What it does |
| --- | --- |
| `queryLens.color` | Turns the colors on or off. |
| `queryLens.findUnmarked` | Turn it off to look at marked queries only. |
| `queryLens.languages` | The languages to look for: `graphql`, `sql`, `mongodb`. |
| `queryLens.keywordCase` | `keep`, or `upper` for upper case SQL keywords when formatting. |
| `queryLens.lineWidth` | Formatting starts a new line when a line gets longer than this. 100 at first. |

## Good to know

- A query that is put together from many pieces, with code in between, is not found.
- Some strings are never formatted: those with `trimMargin`, with comments between the parts, or with an incomplete
  query. In `.sql` files, everything from the first stored procedure on stays as it is.
- Queries are not checked against a schema or tables, and not run. Checks are planned.

## Install

- **Cursor**: Extensions panel, search for "Query Lens", or see it on
  [Open VSX](https://open-vsx.org/extension/ziadjendi/query-lens).
- **VS Code**: Extensions panel, search for "Query Lens", or see it on the
  [Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=ziadjendi.query-lens).

See the [changelog](CHANGELOG.md) for what changed in each version.

## Feedback

- **Something wrong?** [Report it](../../issues/new?template=bug_report.yml).
- **Have an idea?** [Suggest it](../../issues/new?template=feature_request.yml).
- **A question?** [Ask in Discussions](../../discussions) or open an issue.

Click **Watch**, then **Custom**, then **Releases** to hear about new versions.

## Licence

Free to use; see [LICENSE](LICENSE). Query Lens includes the open source library
[GraphQL.js](https://github.com/graphql/graphql-js); its licence is in `THIRD-PARTY-NOTICES.txt` in the package.
