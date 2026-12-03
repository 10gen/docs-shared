To use the {+csharp-driver-full+} to add a ``$changeStreamSplitLargeEvent``
stage to an aggregation pipeline, call the
`ChangeStreamSplitLargeEvent() <{+csharp-api-docs+}/MongoDB.Driver/MongoDB.Driver.PipelineStageDefinitionBuilder.ChangeStreamSplitLargeEvent.html>`__
method on a ``PipelineDefinition`` object.

This example performs the following actions:

#. Inserts a document with a ``LargeField`` value close to 16 MB
#. Enables pre- and post-images on the collection
#. Opens a change stream that requests the pre- and post-images of the
   document and applies the ``$changeStreamSplitLargeEvent`` stage
#. Updates the document's ``LargeField`` with a new value close to
   16 MB, which generates a change event that exceeds 16 MB
#. Prints the ``splitEvent`` field of each returned fragment, which
   identifies the fragment index and the total number of fragments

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
