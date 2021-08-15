`npm i @prettier/plugin-ruby`<br/>
<br/>
Make .prettierrc.json file on home directory<br/>
{<br/>
    "printWidth": 80,<br/>
    "tabWidth": 4,<br/>
    "rubySingleQuote": false,<br/>
    "trailingComma": "none"<br/>
}<br/>
https://qiita.com/koshilife/items/c112c57673721e3d0015<br/>
<br/>
Format all .rb files<br/>
`find . -name *.rb | xargs node_modules/.bin/prettier --write`