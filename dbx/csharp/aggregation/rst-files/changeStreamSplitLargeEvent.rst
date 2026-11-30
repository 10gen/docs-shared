.. sharedinclude:: dbx/csharp/aggregation/method-intro.rst

   .. replacement:: stage-name

      ``$changeStreamSplitLargeEvent``

   .. replacement:: method-name-and-link

      `ChangeStreamSplitLargeEvent() <{+csharp-api-docs+}/MongoDB.Driver/MongoDB.Driver.PipelineStageDefinitionBuilder.ChangeStreamSplitLargeEvent.html>`__

   .. replacement:: stage-specific-info

   .. replacement:: method-description

      splits events exceeding 16 MB into fragments and returns them sequentially in
      a change stream cursor. The ``splitEvent`` field in each fragment shows the
      fragment index and total count.

   .. replacement:: more-method-description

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
