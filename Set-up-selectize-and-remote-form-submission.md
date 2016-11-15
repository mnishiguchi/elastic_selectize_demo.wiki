# Setting up selectize and elasticsearch

## Views

#### Search form partial
- Set the `remote` option `true` to activate remote form submission.
- Use a `input` tag for selectize.
- Give the `input` field a `name` attribute for Rails to use as a param key.
- Give the `input` field a `id` attribute for Selectize to access the element.
- The `submit` tag can be hidden if we trigger the search on change.


```slim
= form_tag featured_properties_path, method: :get, remote: true do |f|
  .row
    .col-md-9
      input#property_container_name [name="property_container_name"]
    .col-md-3
      .pull-right
        button.btn.btn-secondary [type="reset"]
          = fa_icon("times")
        button.btn.btn-primary [type="submit" hidden]
          = fa_icon("search")
  br
  .row
    .col-sm-6
      = publish_status_select_tag(params)
    .col-sm-6
      = active_status_select_tag(params)

javascript:

  $(document).on('turbolinks:load', function() {
    window.app.selectizeFeaturedProperties();
  })
```

#### Search result table partial

```slim
#search_result.search_result
  = render "search_result"
```

#### View helpers

```rb
def total_count_text(results)
  "#{pluralize(results.try!(:total_count), "record")} found"
end

def publish_status_select_tag(params)
  options = %w(published unpublished).map(&:titleize)
  select_tag(
    "publish_status",
    options_for_select(options, params[:publish_status]),
    include_blank: true,
    class: "form-control"
  )
end
```

---


## Routes / Controllers

```rb
class FeaturedPropertiesController < ApplicationController

  # GET /featured_properties
  def index
    search = FeaturedPropertySearch.new(search_params).search

    @featured_properties = search[:results]
    @active_filters      = search[:active_filters]

    respond_to do |format|
      format.html { render "index" }
      format.js {
        # NOTE: We must explicitly disable layout here because Rails thinks we
        # want to use "pulse" layout that we specify in the ApplicationController.
        render "index", layout: false
      }
    end
  end

  # GET /featured_properties/autocomplete.json
  def autocomplete
    render json: FeaturedPropertyAutocomplete.new(search_params).json
  end

  private def search_params
    params.permit! # TODO: make a whitelist.
  end
end
```

---


## Model

```rb
class FeaturedProperty < ApplicationRecord

  # Register this model for searchkick.
  searchkick

  # If associated models are involved in the search, we need to reindex them
  # every time those models' data update.
  # https://github.com/ankane/searchkick#associations
  belongs_to :property_container
  after_commit :reindex_property_container

  def reindex_property_container
    property_container.reindex # or reindex_async
  end

  # Allows us to control what data is indexed for searching.
  # https://github.com/ankane/searchkick#indexing
  # NOTE: We need to reindex after making changes to the search attributes.
  def search_data
    merge = {
      property_container_id:   property_container_id,
      property_container_name: property_container.name,
    }
    attributes.merge(merge)
  end
end
```


---


## Searches

#### configure the searching

```rb
class FeaturedPropertySearch
  attr_reader :search_params, :query

  def search_model
    FeaturedProperty
  end

  # Returns an Searchkick::Results object which responds like an array.
  def initialize(search_params)
    @search_params = search_params
    @query         = query
  end

  def query
    search_params[:q].presence || "*"
  end

  def search
    # Invoke Searchkick's search method with our search constraints.
    @results ||= search_model.search(query, search_constraints)

    # Wrap the information as a hash and pass it to PropertiesController.
    {
      results:        @results,
      active_filters: active_filters
    }
  end

  private def search_constraints
    {
      match:        :word_start,
      misspellings: { below: 5 },
      limit: 30,
      where: where,
      order: order,
      page:  search_params[:page],
      per_page: 20
    }
  end

  # We specify the where clause for the search if needed.
  private def where
    where = {}

    # param => comma-separated multi-item string
    # where => array of strings
    if search_params[:property_container_name].present?
      where[:property_container_name] = search_params[:property_container_name].split(",")
    end

    # ...

    return where
  end

  private def order
    return {} unless search_params[:sort_attribute].present?

    order = search_params[:sort_order].presence || :asc
    { search_params[:sort_attribute] => order }
  end

  # This can be used for displaying active filters in UI.
  private def active_filters
    @active_filters ||= begin
      slice = [
        "q",
        "property_container_name",
        "sort_attribute",
        "sort_order",
      ]
      search_params.to_h.slice(*slice).reject { |_, v| v.blank? }
    end
  end
end
```

#### Configure the autocomplete suggestion
We subclass the main search class and override methods to suit the autocomplete suggestions.

```rb
class FeaturedPropertyAutocomplete < FeaturedPropertySearch

  def json
    results = search_model.search(query, search_constraints)

    # Selectize.js requires us to return a json object for the suggestion list.
    {
      results: results
    }
  end

  private def search_constraints
    {
      match:        :word_start,
      misspellings: { below: 5 },
      load:  false,
      where: where,
    }
  end
end
```

---


## JS

```js
// http://stackoverflow.com/a/32082914/3837223
window.require = require;

// Specify the selector of the element that will be selectized.
const elementSelector = '#property_container_name';

let selectizeObject = null;

// ...

function selectizeFeaturedProperties() {

  // ...

  // https://github.com/selectize/selectize.js/blob/master/docs/usage.md#data_searching
  const $selectizedElement = $(elementSelector).selectize({
      valueField   : 'property_container_name', // For the values to submit.
      labelField   : 'property_container_name', // For the tags in the input field.
      searchField  : ['property_container_name', 'notes'],
      render       : { option: renderOption },
      load         : load,
      onLoad       : onLoad,
      onChange     : onChange,
      preload      : false,
      placeholder  : "Type a keyword and select...",
  })[0];

  // Store the reference to the selectize instance.
  // https://github.com/selectize/selectize.js/blob/master/docs/api.md#selectize-api
  selectizeObject = $selectizedElement.selectize;

  // Set up the clear button.
  $('button[type="reset"]').on('click', function(event){
    // Prevent select tags from being reset.
    event.preventDefault();

    // Remove the entire query string.
    clearQueryString();

    // Clear all the selected selectize items.
    selectizeObject.clear();
  });

  // Trigger submit when selection is changed.
  $('select#publish_status').on('change', function(){
    $('button[type="submit"]').click();
  });

  // Add loading message when submit button is clicked.
  $('button[type="submit"]').on('click', function(){
    $('#search_result table').append(`
      <div style="position:absolute;top:0;left:0;width:100%;height:100%;background:rgba(0,0,0,0.4);">
        <div class="h2" style="color:white;position:absolute;top:40vh;left:40vw;">
          <i class="fa fa-cog fa-spin fa-3x fa-fw"></i>
          <span class="sr-only">Loading...</span>
          Loading...
        </div>
      </div>
    `);
  });
}

function load(query, callback) {
    if (!query.length) { return callback(); }

    $.ajax({
        url: `../featured_properties/autocomplete.json?q=${encodeURIComponent(query)}`,
        type: 'GET',
        error: reason => {
            callback(reason);
        },
        success: res => {
            console.log(res.results)
            callback(res.results.slice(0, 10));
        }
    });
}

function renderOption(item, escape) {
    console.log("selectizeFeaturedProperties:renderOption");

    return (`
        <div>
          <span class="title">
            <span class="name">${escape(item.property_container_name)}</span>
          </span>
          <span class="notes">
            ${escape(item.notes)}
          </span>
          <ul class="meta">
            <li class="created_at">
              <span>${escape(item.created_at)}</span>
            </li>
            <li class="updated_at">
              <span>${escape(item.updated_at)}</span>
            </li>
          </ul>
        </div>
    `);
}

// ...

module.exports = selectizeFeaturedProperties;
```
