#ARIndexer#

ARIndexer provides basic indexing and text search for ActiveRecord models. You choose which fields to index per model, and the index is automatically generated/updated on create/edit.

##Installation##

Add ARIndexer to your Gemfile
    
    gem 'ar-indexer'

Write a migration to add a reverse_indices table to the database (Rails migration generator coming soon)

    class CreateReverseIndices < ActiveRecord::Migration
      def change
        create_table :reverse_indices do |t|
          t.string :model_name
          t.string :word
          t.text :id_list
        end
        add_index :reverse_indices, [:model_name, :word], :unique => true
      end
    end

##Usage##

Have an ActiveRecord model? Want to index some text for searching? Just add the `has_reverse_index` to your model and provide an array of string or text fields to index.

    class Article < ActiveRecord::Base
      has_reverse_index([:title, :content])
    end
