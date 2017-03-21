Welcome to the dagger2-clean-mvp-example wiki!

Here we will document some of the conventions followed during the Development

# Naming conventions

# Java

UI Classes conventions are the ones followed by Android, plus some more trivial ones

 - activities: Must end with `Activity`. e.g. `UserDetailActivity`, `UsersActivity`
 - fragments: Must end with `Fragment`. e.g. `UserProfileFragment`
 - CustomViews: Must end with `View`, e.g. `GroupStatsView`
 - renderers: Must finish with `Renderer`
 - layouts: everything lowercase, words separated by underscores, starting with layout type
    - view_group_stats.xml
    - row_user.xml
    - activity_users.xml
    - fragment_user_profile.xml
 - widgets: structure will be composed by:
    - screen name separated by underscores
    - type of widget (tv for `Textview`, et for `EditText`, iv for `ImageView`, lyt for Layouts)
    - semantic name of the widget, optionally separated by underscores
    - examples: user_profile_tv_name, user_detail_et_description

# Kotlin

In Kotlin we will be using `anko`, so widgets naming will be simpler. Rest will remain the same.

 - widgets: structure will be composed by:
    - widget type (tv, et, lyt, v, iv...)
    - semantic name (title, fullDescription, text)

We will always keep semantic names as simple as possible. For example, we will use `text` instead of `fullDescription` or `descriptiveText`