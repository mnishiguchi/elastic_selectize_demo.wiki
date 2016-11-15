## When custom layout is used
- [http://guides.rubyonrails.org/layouts_and_rendering.html](http://guides.rubyonrails.org/layouts_and_rendering.html)

#### Problems
- By default, Rails seems to render an html template no matter format (html, js, json, etc) we use.
- Because Rails renders the `*.html.erb` template instead of our expected `*.js.erb` template, the page looks like it just reloads. 

#### Solutions
- We can explicitly specify that we do not want to render html.

```rb
  def index
    @published_status = params[:published_status]

    search = FeaturedPropertySearch.new(featured_property_params).search
    @featured_properties = search[:results]
    
    respond_to do |format|
      format.html { render "index" }
      format.js {
        # NOTE: We must explicitly disable layout here because Rails thinks we
        # want to use "pulse" layout that we specify in the ApplicationController.
        render "index", layout: false
      }
    end
  end
```

#### Debugging

Utilize Rails Ajax custom events

- [https://github.com/rails/jquery-ujs/wiki/ajax](https://github.com/rails/jquery-ujs/wiki/ajax
)

```js
  $(elementSelector).closest("form").on("ajax:success", (e, data, status, xhr) => {
    console.log("ajax:success")
  })
  $(elementSelector).closest("form").on("ajax:complete", (xhr, status) => {
    console.log("ajax:complete")
    console.log(xhr)
    console.log(status)
  })
  $(elementSelector).closest("form").on("ajax:send", (e, data, status, xhr) => {
    console.log("ajax:send")
  })
  $(elementSelector).closest("form").on("ajax:before", (e, data, status, xhr) => {
    console.log("ajax:before")
  })
```

