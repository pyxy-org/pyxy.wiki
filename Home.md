# pyxy

## Raw Markup implementation checklist

* [ ] Implementation
  * [x] Initial Proof-of-Concept
  * [ ] Support more Python versions
  * [ ] Automated test workflows
* [ ] Basic syntax support
  * [x] Sublime Text
    * Done by [yyjhao/sublime-pyxl](https://github.com/yyjhao/sublime-pyxl)
  * [ ] PyCharm
    * Need update for [christoffer/pycharm-pyxl](https://github.com/christoffer/pycharm-pyxl)
  * [ ] VSCode
    * [No plugins for pyright](https://github.com/microsoft/pyright/issues/607), so it'd have to be a fork...
* [ ] Type checker / linter support
  * [ ] Initial workflow, "compilation" step (yuck)
  * [ ] mypy plugin
  * [ ] pyright fork... (?)