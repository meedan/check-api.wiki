# List of some changes after Rails 5 upgrade with diff examples

## Models inherit from ApplicationRecord instead of ActiveRecord::Base

```ruby
-class ProjectMedia < ActiveRecord::Base
+class ProjectMedia < ApplicationRecord
```
## Replace before_filter by before_action

`before_filter` and `skip_before_filter` are deprecated
```ruby
-      skip_before_filter :authenticate_from_token!
-      before_filter :authenticate_user!
+      skip_before_action :authenticate_from_token!
+      before_action :authenticate_user!
```
## Tasks can be executed using rails instead of rake

Both works, we can either use rails for everything or we can use rake for everything.

```ruby
-bundle exec rake db:create
+bundle exec rails db:create
```

## ActiveRecord migrations now need to be tagged with the Rails version they are created under

```ruby
-class CreateProjects < ActiveRecord::Migration
+class CreateProjects < ActiveRecord::Migration[4.2]
```
If generating a migration with `bundle exec rails generate migration <migration>`, the file will be generated with the right tag.
If creating the file, should add the Rails version, currently `5.2` as `ActiveRecord::Migration[5.2]`

## Replace namespace to scope on routes

```ruby
-      namespace :v2, module: false do
+      scope :v2 do
```

**Error:** `NameError: JSONAPI: Could not find resource 'api/v2/false/workspaces'. (Class Api::V2::False::WorkspaceResource not found)`

## Replace deprecated render text

`render text:` must be replaced by `render plain:`

```ruby
-        render text: ''
+        render plain: ''
```

**Error:** 
```
DEPRECATION WARNING: `render :text` is deprecated because it does not actually render a `text/plain` response. Switch to `render plain: 'plain text'` to render as `text/plain`, `render html: '<strong>HTML</s
trong>'` to render as `text/html`, or `render body: 'raw'` to match the deprecated behavior and render with the default Content-Type, which is `text/html`
```

## Arguments sent on functional test must use params key

```ruby
-    get :slack_user, uid: 'U123'
+    get :slack_user, params: { uid: 'U123' }
```

**Error:** `DEPRECATION WARNING: Using positional arguments in functional tests has been deprecated, in favor of keyword arguments, and will be removed in Rails 5.1`

## Fix deprecation warning on has_paper_trail

```ruby
-  has_paper_trail on: [:create, :update], if: proc { |_x| User.current.present? }, class_name: 'Version'
+  has_paper_trail on: [:create, :update], if: proc { |_x| User.current.present? }, versions: { class_name: 'Version' }
```
    
**Error:** 
```
DEPRECATION WARNING: Passing Version class name as `has_paper_trail class_name: "Version"` is deprecated. Use `has_paper_trail versions: {class_name: "Version"}` instead. The hash you pass to `versions:` is now passed directly to `has_many`.
```

## Replace table_exists? by data_source_exists?

```ruby
-  if ApplicationRecord.connection.table_exists?(:dynamic_annotation_annotation_types)
+  if ApplicationRecord.connection.data_source_exists?(:dynamic_annotation_annotation_types)
```

**Error:** `DEPRECATION WARNING: #table_exists? currently checks both tables and views. This behavior is deprecated and will be changed with Rails 5.1 to only check tables. Use #data_source_exists? instead.`

## Replace uniq by distinct in Relations

```ruby
-    .where("a.id" => nil).uniq.find_each do |pm|
+    .where("a.id" => nil).distinct.find_each do |pm|
```

**Error:** `DEPRECATION WARNING: uniq is deprecated and will be removed from Rails 5.1 (use distinct instead)`

## Replace returning false to throw(:abort) as a way to halt Active Record callback chains

```ruby
   def can_destroy_user
     count = ProjectMedia.where(user_id: self.id).count
-    return false if count > 0
+    throw :abort if count > 0
   end
```

**Error:** 
```
DEPRECATION WARNING: Returning `false` in Active Record and Active Model callbacks will not implicitly halt a callback chain in Rails 5.1. To explicitly halt the callback chain, please use `throw :abort` instead
```

## belongs_to: it's required to have the associated record present by default
    
When it's not required should use `optional: true`

```ruby 
-  belongs_to :source
+  belongs_to :source, optional: true
```

## delete_all doesn't accept argument

```ruby
-    DynamicAnnotation::Field.delete_all(:field_type => 'task_reference')
+    DynamicAnnotation::Field.where(:field_type => 'task_reference').delete_all
```

## ActiveRecord dirty methods changed behavior

`attribute_changed?` changed to `saved_change_to_attribute?`
```ruby
-      self.data_changed? && !self.team_task_id
+      self.saved_change_to_data? && !self.team_task_id
```

`changes` changed to `saved_changes`:
```ruby
-  after_update :apply_rules_and_actions_on_update, if: proc { |pm| pm.changes.keys.include?('read') }
+  after_update :apply_rules_and_actions_on_update, if: proc { |pm| pm.saved_changes.keys.include?('read') }
```

`attribute_was` versus `attribute_before_last_save`:
- `attribute_before_last_save` is used when the data was saved successfully
- For validation callbacks, when the record is not saved yet, should use `attibute_was`

More info: https://www.fastruby.io/blog/rails/upgrades/active-record-5-1-api-changes.html

## Required default key on I18n

```ruby
-      raise I18n.t(:permission_error, "Sorry, you are not allowed to do this")
+      raise I18n.t(:permission_error, default: "Sorry, you are not allowed to do this")
```
## ActiveRecord_Relation is defined as a private constant now

```ruby
-    Relationship::ActiveRecord_Relation.any_instance.stubs(:all).returns([Relationship.new(source_id: 1), Relationship.new(source_id: 2)])
+    Relationship.all.class.any_instance.stubs(:all).returns([Relationship.new(source_id: 1), Relationship.new(source_id: 2)])
```