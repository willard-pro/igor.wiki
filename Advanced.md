# Advanced

## Igor Domain Language

 Below is an example of the syntax and keywords used to construct a module with it's available functionalty.

```json
{
  "module": {
    "name": "database",
    "label": "Database",
    "type": "bash",
    "configurable": "true"
  },
  "required": {
    "commands": [
      "mysql",
      "grep",
      "docker"
    ]
  },  
  "pages": [
    {
      "name": "main",
      "label": "Database Administration",
      "command": "${page:database_action}",
      "prompts": [
        {
          "label": "Select database",
          "name": "database_selected",
          "options": "${command:get_databases}"
        },
        {
          "label": "Are you sure you want to select all databases",
          "name": "database_select_all",
          "format": "continue",
          "condition": "${value:prompt.database_selected} == 'all'"
        }
      ]
    }
  ]
}
```
