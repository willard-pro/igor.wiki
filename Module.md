### Module

From the **user** perspective a module is a set of related functions, for example functions related to a developer managing a database,  restoring of the local database with data from either mock source or a backup...

From a **developer** perspective a module is a contained unit of scripts which is provides a user one or more pages, each with one or more prompts, leading to different outcomes.

A module may require additional configuration per environment, such as the name of a docker container in order to mange it. These kind of configurations could be stored in a configuration file on another location within the environment.

If the module requires upront configuration, please provide a page named *configure*, which will be displayed to the user to complete.

```json
{
  "module": {
    "name": "module_admin",
    "label": "Dr. Frankenstein",
    "type": "bash",
    "configurable": "fasle"
  }
}
```

| Name         | Description                                                                                                                         | Required |
| ------------ | ----------------------------------------------------------------------------------------------------------------------------------- |:--------:|
| name         | Unique name to identify module within the module registry                                                                           | x        |
| label        | Display name of module to user                                                                                                      | x        |
| type         | For now only bash scripts are supported                                                                                             | x        |
| configurable | If true, Igor will confirm if the user has completed the module configuration, otherwise Igor will request the user to complete it. | x        |

### Required Commands

Igor needs to know of all the commands, inclusive of binaries and scripts, which will be executed by the module, in order to check that the required commands is available on the CLI path.  This is to ensure that the module has access to all it's underlying exectable resources.

```json
{
  "required": {
    "commands": [
      "docker",
      "sed",
      "grep"
    ]
  }
}
```

| Name     | Description                                                                                                                   | Required |
| -------- | ----------------------------------------------------------------------------------------------------------------------------- |:--------:|
| commands | List of executables that should be available on the command line for Igor to invoke the functionality provided by the module. |          |
