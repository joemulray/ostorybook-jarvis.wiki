### Structure

```sh
├── modules/         # home for various features
├── modules/src/     # code goes here
├── modules/tests/   # tests go here
├── data/            # home for shared data
├── templates/       # for sending structured messages
├── CONTRIBUTING.md  # contributing guidelines
└── jarvis.py        # the main bot
```

### Simple Design Approach

![alt text](https://github.com/joemulray/ostorybook-jarvis/blob/master/images/structure.png "Structure")


### Module Structure

![Higher Structure](https://github.com/joemulray/ostorybook-jarvis/blob/master/images/Module%20Diagram.jpg "Higher Structure")


> User input feedback -> api parses information and sends request to specific module -> returns requested information