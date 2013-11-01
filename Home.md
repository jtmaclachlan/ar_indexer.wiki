#ARIndexer#

ARIndexer provides basic indexing and text search for ActiveRecord models. You choose which fields to index per model, and the index is automatically generated/updated on create/edit.

##Installation##

1. Add ARIndexer to your Gemfile
    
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

2. Write a migration to add a reverse_indices table to the database