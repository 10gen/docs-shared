To use the {+csharp-driver-full+} to add a ``$set`` stage to an
aggregation pipeline, call the `Set()
<{+csharp-api-docs+}/MongoDB.Driver/MongoDB.Driver.PipelineStageDefinitionBuilder.Set.html>`__
method on a ``PipelineDefinition`` object.

The following example creates a pipeline stage that matches on the
``Movie`` document with the title ``"The Godfather"`` and sets its
``Rated`` field to ``"UNRATED"``:

.. io-code-block::
   :copyable: true

   .. input:: /code-examples/tested/csharp/driver/Aggregation/Builders/Set.snippet.set.cs
      :language: csharp
      :category: usage example

   .. output:: /code-examples/tested/csharp/driver/Aggregation/Builders/OutputFiles/SetOutput.txt
      :language: json
      :visible: false
