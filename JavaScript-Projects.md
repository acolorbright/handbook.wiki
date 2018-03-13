## Internal Tools

### Browserslist Config
[@acolorbright/browserslist-config](https://github.com/acolorbright/browserslist-config)  
The standard list of browsers supported by ACB, exported as a [browserslist](https://github.com/ai/browserslist) config.

### Babel Preset
[babel-preset-acb](https://github.com/acolorbright/babel-preset-acb)  
Targets current node + supported browsers as defined by [@acolorbright/browserslist-config](https://github.com/acolorbright/browserslist-config).
  - presets:
    * babel-preset-env
    * React
    * stage 2
  - plugins:
    * JSX control statements
    * object rest/spread