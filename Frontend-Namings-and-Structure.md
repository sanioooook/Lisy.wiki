Please, be sure you know about cases, if no read [this](https://medium.com/better-programming/string-case-styles-camel-pascal-snake-and-kebab-case-981407998841)

## File Structure and File Names

We have next file tree
> components
> > _component-name_
> > > _component-name_.component.html  
> > > _component-name_.component.css  
> > > _component-name_.component.js  
> > > _component-name_.component.vue  

> layouts  
> > _layout-name_
> > > _layout-name_.layout.html  
> > > _layout-name_.layout.css  
> > > _layout-name_.layout.js  
> > > _layout-name_.layout.vue   

> views
> > _view-name_  
> > > _view-name_.view.html  
> > > _view-name_.view.css  
> > > _view-name_.view.js  
> > > _view-name_.view.vue  

> store
> > _store-name_.store.js
> > store.js

**Example** for film card component:

> components
>> _trip-card_
>>> _trip-card_.component.html  
>>> _trip-card_.component.css  
>>> _trip-card_.component.js  
>>> _trip-card_.component.vue  


**!Important:**
* file-name in kebab-case
* if you create new root folder of views, components etc level - add path to vue config
* structure of name `file-name-in-kebab.folder.ext`

## Vue structures namings

We have prefix for our component - mmt (**M**ake**M**e**T**rip)

So, simple rules for js:
* name of component's classes with prefix in upper CamelCase - `MmtTripCard`
* name of views's classes without prefix, but with View in the end of name in upper CamelCase - `FutureTripsView`
* name of layouts's classes without prefix, but with Layout in the end of name in upper CamelCase - `MenuLayout`
* component's variables, methods etc - in lower camelCase - `isValid`, `onInput` etc
* constants are in Snake Case (All Caps) - `TRIP_IN_TRIP`

About Components Namings (Tags)
* name property of component (future tag of component) - in kebab-case - so `<mmt-trip-card/>`
* name property of view (future tag of component) - in kebab-case - so `<future-trips-view/>`
* name property of layout (future tag of component) - in kebab-case - so `<menu-layout/>`
* name of properties for component, layout, etc - in lower camelCase - so `<mmt-trip-card isHorisontal/>`

## CSS 

* name of classes in lower kebab-case `<div class="class-name"/>`
* one selector per line
    
```
.selector-1,
.selector-2 {
  ...
}
```

## Routes names

### Frontend
in kebab - `/future-trips`

### API
in lower camelCase - `api/userSettings`
