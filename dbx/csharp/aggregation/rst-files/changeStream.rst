To use the {+csharp-driver-full+} to add a ``$changeStream`` stage to an
aggregation pipeline, call the
`ChangeStream() <{+csharp-api-docs+}/MongoDB.Driver/MongoDB.Driver.PipelineStageDefinitionBuilder.ChangeStream.html>`__
method on a ``PipelineDefinition`` object.

The following example creates a pipeline stage that returns a change stream
cursor:

.. literalinclude:: /code-examples/tested/csharp/driver/Aggregation/Builders/ChangeStream.snippet.change-stream.cs
   :language: csharp
   :copyable: true
   :category: usage example

You can use a `ChangeStreamStageOptions <{+csharp-api-docs+}/MongoDB.Driver/MongoDB.Driver.ChangeStreamStageOptions.html>`__
object to customize the behavior of the change stream.
The following example performs the same ``$changeStream`` operation as the previous
example, but specifies the following options:

- The ``FullDocument`` option specifies that change notifications don't include a
  copy of the full document when modified by update operations.
- The ``StartAtOperationTime`` option specifies the logical starting point for the
  change stream.

.. literalinclude:: /code-examples/tested/csharp/driver/Aggregation/Builders/ChangeStream.snippet.change-stream-options.cs
   :language: csharp
   :copyable: true
   :category: usage example

.. note:: Prefer the ``Watch()`` Method

   Where possible, use the ``IMongoCollection<TDocument>.Watch()`` method instead
   of this aggregation stage. Use the ``ChangeStream()`` method
   only if subsequent stages project away the resume token (``_id``) or if you don't
   want the resulting cursor to automatically resume.
