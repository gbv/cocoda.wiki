This page tracks <https://github.com/gbv/cocoda/issues/583> with additional notes and discussion

The [vue3 branch](https://github.com/gbv/cocoda/tree/vue3) is automatically deployed at <https://coli-conc.gbv.de/cocoda/vue3/>.

## [Remove APIs](https://v3-migration.vuejs.org/breaking-changes/#removed-apis)

*Please check if Cocoda feature has been removed from Cocoda code or it never used the feature anyway*

- [x] [keyCode support as v-on modifiers](https://v3-migration.vuejs.org/breaking-changes/keycode-modifiers.html)
- [x] [$on, $off and $once instance methods](https://v3-migration.vuejs.org/breaking-changes/events-api.html)
- [x] [Filters](https://v3-migration.vuejs.org/breaking-changes/filters.html)
- [ ] [Inline templates attributes](https://v3-migration.vuejs.org/breaking-changes/inline-template-attribute.html)
- [x] [$children instance property](https://v3-migration.vuejs.org/breaking-changes/children.html)
- [ ] [propsData option](https://v3-migration.vuejs.org/breaking-changes/props-data.html)
- [x] $destroy instance method. Users should no longer manually manage the lifecycle of individual Vue components.
- [ ] Global functions set and delete, 
- [x] and the instance methods $set and $delete. They are no longer required with proxy-based change detection.