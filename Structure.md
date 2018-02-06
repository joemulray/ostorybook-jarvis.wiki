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


![Higher Structure](https://github.com/joemulray/ostorybook-jarvis/commit/96294bd60b85fd81b4ff6e125c1dc2c340787529 "Higher Structure")

> User input feedback -> api parses information and sends request to specific module -> returns requested information