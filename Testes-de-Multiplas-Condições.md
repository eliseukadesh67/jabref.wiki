# Tabela de Multiplas Condições

## Metodo StudyDatabase.equals()

| Casos teste | Condição                                              | Situação para true                                    | Situação para false                                   |
|-------------|-------------------------------------------------------|-------------------------------------------------------|-------------------------------------------------------|
| 2           | comparedObject == null                                | comparedObject == null                                | comparedObject != null                                |
| 1           | isEnabled() != comparedObject.isEnabled()             | isEnabled() != comparedObject.isEnabled()             | isEnabled() == comparedObject.isEnabled()             |
| 1           | isEnabled() == comparedObject.isEnabled()             | isEnabled() == comparedObject.isEnabled()             | isEnabled() != comparedObject.isEnabled()             |
| 5           | comparedObject != null                                | comparedObject != null                                | comparedObject == null                                |
| 2           | current.getName() == null                             | current.getName() == null                             | current.getName() != null                             |
| 3           | current.getName().equals(that.getName()) == true      | current.getName().equals(that.getName()) == true      | current.getName().equals(that.getName()) == false     |
| 1           | current.getName().equals(that.getName()) == false     | current.getName().equals(that.getName()) == false     | current.getName().equals(that.getName()) == true      |
| 1           | coparedObject.getName() == null                       | coparedObject.getName() == null                       | coparedObject.getName() != null                       |
| 1           | coparedObject.getName() != null                       | coparedObject.getName() != null                       | coparedObject.getName() == null                       |
| 1           | currentObject.getClass() != comparedObject.getClass() | currentObject.getClass() != comparedObject.getClass() | currentObject.getClass() == comparedObject.getClass() |
| 5           | currentObject.getClass() == comparedObject.getClass() | currentObject.getClass() == comparedObject.getClass() | currentObject.getClass() != comparedObject.getClass() |