# Guide book

The guide book built in to LibrarianLib is based almost entirely around JSON files. The JSON files are language-specific, and will fall back to en_US if the entry doesn't exist in the current language.

The entire guide is built from pages. Entries are a JSON file, and each one can have 1 or more pages. The pseudocode definition of an entry is as follows:

```
{
    "title": << title >>
    << global data >>
    "pages":[
        {
            "type": << type >>
            << page data >>
        }
        << more pages >>
    ]
}
```

Global data generally data that wraps applies to multiple pages. For example, text pages can pull a specific page of text from a large block of text, removing the need to specify the text on each page and handle wrapping along multiple pages yourself.

Page data is data the page uses to display itself. For example, the text page has a property to specify what text to display, and the structure page has a property to specify what structure file to load.