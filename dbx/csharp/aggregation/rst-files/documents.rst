To use the {+csharp-driver-full+} to add a ``$documents`` stage to an
aggregation pipeline, call the `Documents()
<{+csharp-api-docs+}/MongoDB.Driver/MongoDB.Driver.PipelineStageDefinitionBuilder.Documents.html>`__
method on a ``PipelineDefinition`` object.

The following example creates a pipeline stage that creates three
documents:

.. io-code-block::
   :copyable: true

   .. input:: /code-examples/tested/csharp/driver/Aggregation/Builders/Documents.snippet.documents.cs
      :language: csharp
      :category: usage example

   .. output:: /code-examples/tested/csharp/driver/Aggregation/Builders/OutputFiles/DocumentsOutput.txt
      :language: json
      :visible: false
