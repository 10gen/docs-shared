To add a ``$project`` stage with the {+csharp-driver-full+}, call
the ``Project()`` method on a ``PipelineDefinition`` object and
pass a ``ProjectionDefinitionBuilder<TDocument>`` object.
``TDocument`` is the class that represents the collection's
documents.

Include Specific Fields in Output Documents
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

To include specific fields when you use the .NET/C# driver, call the
``Include()`` method on the projection builder. You can chain
``Include()`` calls to include multiple fields.

The following code example produces a document that includes only the
``_id``, ``plot``, and ``title`` fields:

.. io-code-block::
   :copyable: true

   .. input:: /code-examples/tested/csharp/driver/Aggregation/Builders/Project.snippet.include.cs
      :language: csharp
      :category: usage example

   .. output:: /code-examples/tested/csharp/driver/Aggregation/Builders/OutputFiles/IncludeOutput.txt
      :language: json
      :visible: false

Exclude Fields from Output Documents
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

To exclude a field from the result documents when you use the .NET/C#
driver, call the ``Exclude()`` method on the projection builder. You can
chain ``Exclude()`` calls to exclude multiple fields.

The following code example produces a document that excludes the
``Type`` field:

.. io-code-block::
   :copyable: true

   .. input:: /code-examples/tested/csharp/driver/Aggregation/Builders/Project.snippet.exclude-fields.cs
      :language: csharp
      :category: usage example

   .. output:: /code-examples/tested/csharp/driver/Aggregation/Builders/OutputFiles/ExcludeFieldsOutput.txt
      :language: json
      :visible: false

By default, result documents include the ``_id`` field. The
following example excludes ``_id`` but includes the ``plot`` and
``title`` fields:

.. io-code-block::
   :copyable: true

   .. input:: /code-examples/tested/csharp/driver/Aggregation/Builders/Project.snippet.exclude-id.cs
      :language: csharp
      :category: usage example

   .. output:: /code-examples/tested/csharp/driver/Aggregation/Builders/OutputFiles/ExcludeIdOutput.txt
      :language: json
      :visible: false

Exclude Fields from Embedded Documents
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

To exclude a field in an embedded document when using the .NET or
.NET/C# driver, call the ``Exclude()`` method on the projection builder
and pass the path to the corresponding class property. You can
chain ``Exclude()`` calls to exclude multiple fields.

The following code example produces a document that excludes the
``imdb.id`` and ``type`` fields:

.. io-code-block::
   :copyable: true

   .. input:: /code-examples/tested/csharp/driver/Aggregation/Builders/Project.snippet.exclude-fields-embedded.cs
      :language: csharp
      :category: usage example

   .. output:: /code-examples/tested/csharp/driver/Aggregation/Builders/OutputFiles/ExcludeFieldsEmbeddedOutput.txt
      :language: json
      :visible: false

.. note:: Use Strings for Embedded ID Fields

   To project an ID field in an embedded document, specify the field
   name as a string, not a lambda expression.

Conditionally Exclude Fields
~~~~~~~~~~~~~~~~~~~~~~~~~~~~

You can use the variable :variable:`REMOVE` in aggregation expressions
to conditionally suppress a field:

.. io-code-block::
   :copyable: true

   .. input:: /code-examples/tested/csharp/driver/Aggregation/Builders/Project.snippet.exclude-fields-conditional.cs
      :language: csharp
      :category: usage example

   .. output:: /code-examples/tested/csharp/driver/Aggregation/Builders/OutputFiles/ExcludeFieldsConditionalOutput.txt
      :language: json
      :visible: false

.. note:: No Builder for Conditional Exclusion

   The preceding example uses ``BsonDocument`` objects because the
   .NET/C# driver does not provide a builder to conditionally exclude
   fields. Other MongoDB language drivers might support this feature.
   See the `MongoDB driver documentation
   <https://www.mongodb.com/docs/drivers/>`__ for more information.

Include Computed Fields
~~~~~~~~~~~~~~~~~~~~~~~

To include computed fields in the result documents when you use the
.NET/C# driver, call the ``Expression()`` method on the projection
builder and pass an expression that includes the computed fields. For
added type safety, you can define a model class for the result
documents, like the following ``ProjectedMovie`` class:

.. literalinclude:: /code-examples/tested/csharp/driver/Aggregation/Builders/Project.snippet.projected-movie-class.cs
   :language: csharp
   :category: usage example

The following code example produces a document that includes multiple
computed fields:

.. io-code-block::
   :copyable: true

   .. input:: /code-examples/tested/csharp/driver/Aggregation/Builders/Project.snippet.include-fields-computed.cs
      :language: csharp
      :category: usage example

   .. output:: /code-examples/tested/csharp/driver/Aggregation/Builders/OutputFiles/IncludeFieldsComputedOutput.txt
      :language: json
      :visible: false

Project New Array Fields
~~~~~~~~~~~~~~~~~~~~~~~~

To project new array fields in the result documents when you use the
.NET/C# driver, call the ``Expression()`` method on the projection
builder and pass an expression that includes the new array fields. For
added type safety, you can define a model class for the result
documents, like the following ``ProjectedMovie`` class:

.. literalinclude:: /code-examples/tested/csharp/driver/Aggregation/Builders/Project.snippet.projected-movie-class.cs
   :language: csharp
   :category: usage example

The following code example produces documents that include a new array
field, ``crew``, which contains values from the ``directors`` and
``writers`` fields:

.. io-code-block::
   :copyable: true

   .. input:: /code-examples/tested/csharp/driver/Aggregation/Builders/Project.snippet.new-array-fields.cs
      :language: csharp
      :category: usage example

   .. output:: /code-examples/tested/csharp/driver/Aggregation/Builders/OutputFiles/NewArrayFieldsOutput.txt
      :language: json
      :visible: false

If the array specification includes fields that do not exist in a
document, the pipeline substitutes ``null`` as the value for that field.
For example, the following code example projects the fields
``directors``, ``writers``, and a non-existent field, ``makeupArtists``,
as elements in a new field named ``crew``:

.. io-code-block::
   :copyable: true

   .. input:: /code-examples/tested/csharp/driver/Aggregation/Builders/Project.snippet.non-existent-new-array-fields.cs
      :language: csharp
      :category: usage example

   .. output:: /code-examples/tested/csharp/driver/Aggregation/Builders/OutputFiles/NonExistentNewArrayFieldsOutput.txt
      :language: json
      :visible: false

.. note:: Builders Class Prevents Missing Fields

   The preceding example uses ``BsonDocument`` objects because the
   .NET/C# driver returns a compile-time error if you try to use
   builders to add a missing field to an array. Other MongoDB
   language drivers might support this feature. See the `MongoDB
   driver documentation <https://www.mongodb.com/docs/drivers/>`__
   for more information.