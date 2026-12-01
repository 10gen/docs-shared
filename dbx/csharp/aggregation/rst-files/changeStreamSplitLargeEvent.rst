To use the {+csharp-driver-full+} to add a ``$changeStreamSplitLargeEvent``
stage to an aggregation pipeline, call the
`ChangeStreamSplitLargeEvent() <{+csharp-api-docs+}/MongoDB.Driver/MongoDB.Driver.PipelineStageDefinitionBuilder.ChangeStreamSplitLargeEvent.html>`__
method on a ``PipelineDefinition`` object.

The following example creates a pipeline stage that splits events exceeding
16 MB into fragments and returns them sequentially in a change stream cursor.
The ``splitEvent`` field in each fragment shows the fragment index and total
count.

The following ``LargeDocument`` class models the documents in this example:

.. literalinclude:: /code-examples/tested/csharp/driver/Aggregation/Builders/ChangeStreamSplitLargeEvent.snippet.large-document-class.cs
   :language: csharp
   :category: usage example

.. io-code-block::
   :copyable: true

   .. input:: /code-examples/tested/csharp/driver/Aggregation/Builders/ChangeStreamSplitLargeEvent.snippet.change-stream-split-large-event.cs
      :language: csharp
      :category: usage example

   .. output:: /code-examples/tested/csharp/driver/Aggregation/Builders/ChangeStreamSplitLargeEventOutput.txt
      :language: json
