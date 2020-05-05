Set up
1) create views
2) set format as table 
3) in format settings set in _row class_: `id-{{ contact_id }}, link-profile, content`
4) for each fields: 
  * click on _style settings_
  * check _Customize field HTML_
  * check _Create a CSS class_ and put into it: `name, link`

Link on profile is set in loadtable/js/profile.js on line 14