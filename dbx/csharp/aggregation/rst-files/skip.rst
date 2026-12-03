To use the {+csharp-driver-full+} to add a ``$skip`` stage to an
aggregation pipeline, call the `Skip()
<{+csharp-api-docs+}/MongoDB.Driver/MongoDB.Driver.PipelineStageDefinitionBuilder.Skip.html>`__
method on a ``PipelineDefinition`` object.

The following example creates a pipeline stage that sorts movies by
title and ID and skips the first ``5`` documents:

.. io-code-block::
   :copyable: true

   .. input:: /code-examples/tested/csharp/driver/Aggregation/Builders/Skip.snippet.skip.cs
      :language: csharp
      :category: usage example

   .. output:: /code-examples/tested/csharp/driver/Aggregation/Builders/OutputFiles/SkipOutput.txt
      :language: json
      :visible: false
