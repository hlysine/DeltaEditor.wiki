The `qdb` file is a zip archive with question information and media files inside.

## Folder structure

**Sample**

```
Sample.qdb
├───questionset.json
│
└───Media
    ├───665B27AB9C230C5962A1D7BDDCB8495482D3BF0C.png
    ├───C9B088350B0FEFFE59B2ED30A108883006BC9B3F.png
    └───<...>
```

The `qdb` zip archive consists of a `questionset.json` (fixed name) at the root and a `Media` folder (fixed name).

The `Media` folder contains all the imported media files, renamed as their SHA1 hash (Naming as SHA1 hash is not mandatory, but is always the case if there are no manual tampering).

## questionset.json

[See a sample here](https://gist.github.com/Henry-YSLin/e064cf834c9310992cfc67f9e99e3f2e)

`questionset.json` is minified when saved. Structure of the json file is documented below:

-------------------

### Root object

- **Form**

An integer representing the form number. Ranges from 1 to 6.

- **Chapter**

An integer representing the chapter number. Ranges from 0 to 15, but not all values are valid (depends on `Form`)

- **Validation**

A [Validation](#Validation) object

- **Questions**

A list of [Question](#Question) objects

- **Media**

A list of [Media](#Media) objects

-------------------

### Validation

- **Hash**

The SHA1 hash of the minified version of this `questionset.json`, excluding the **Validation** field, when this question set is last validated successfully.

This field is checked against the current SHA1 hash of the `questionset.json` to determine if the file has been edited after validation. 

- **Timestamp**

The time when this question set is last validated, in local time zone expressed in ISO 8601 format.

-------------------

### Question

- **Id**

A unique identifier (GUID) for this question.

- **Text**

The question text, formatted by Markdown, AsciiMath and LaTeX.

- **Answers**

An array of strings with 4 elements. The first one is the correct answer and the remaining 3 are wrong. All answer texts are also formatted by Markdown, AsciiMath and LaTeX.

- **Difficulty**

An integer ranging from 1 to 3

- **Skills**

An array of strings. Each element is a skill code in the format `#.#.#`/`#.#.#.#`/`#.#.#.#.#`.

-------------------

### Media

- **Id**

A unique identifier (SHA1 hash of the file) for this media object

- **FileName**

File path to this file, relative to the root of the zip archive. This is also the file path used in Markdown code.

- **Name**

The original name of the file before import. Not referenced in Markdown code.
