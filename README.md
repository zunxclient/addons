# Zunx add-ons website (GitHub Pages)

Put these files in the repo that serves https://zunxclient.github.io/addons
(repo `zunxclient/addons` with Pages on, or the `addons` folder of `zunxclient/zunxclient.github.io`).

    index.html    the store (reads addons.json)
    add.html      helper page: makes the addons.json entry + sha256 for a .zunx file
    addons.json   the list (starts empty)
    files/        put your .zunx files here (files/<id>.zunx)

Add an add-on: open https://zunxclient.github.io/addons/add.html, choose the .zunx, copy the entry into addons.json,
upload the .zunx into files/, commit. It shows on the store in about a minute.
