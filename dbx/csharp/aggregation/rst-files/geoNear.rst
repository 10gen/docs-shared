The following ``Theater``, ``TheaterLocation``, and
``TheaterAddress`` classes model the documents in the
``sample_mflix.theaters`` collection:

.. literalinclude:: /code-examples/tested/csharp/driver/Aggregation/Builders/GeoNear.snippet.theater-class.cs
   :language: csharp
   :category: usage example

To use the {+csharp-driver-full+} to add a ``$geoNear`` stage to an
aggregation pipeline, call the `GeoNear()
<{+csharp-api-docs+}/MongoDB.Driver/MongoDB.Driver.PipelineStageDefinitionBuilder.GeoNear.html>`__
method on a ``PipelineDefinition`` object.

This method is available only in {+csharp-driver-full+} v3.4
and later.

Maximum Distance
~~~~~~~~~~~~~~~~

The following example creates a pipeline stage that returns documents in
an ``8000`` meter radius of the specified point, in order of ascending
distance. The code includes a ``Query`` parameter that only matches
documents in which the value of the ``location.address.state`` field is
``"NJ"``. The code also stores the calculated distance in the
``distance`` field of the output documents.

.. io-code-block::
   :copyable: true

   .. input:: /code-examples/tested/csharp/driver/Aggregation/Builders/GeoNear.snippet.geo-near.cs
      :language: csharp
      :category: usage example

   .. output:: /code-examples/tested/csharp/driver/Aggregation/Builders/OutputFiles/GeoNearOutput.txt
      :visible: false
      :language: json

Minimum Distance
~~~~~~~~~~~~~~~~

The following example returns the first ``4`` matching documents
outside of an ``8000`` meter radius of the specified point, in
order of ascending distance. The code includes a ``Query``
parameter that only matches documents in which the value of the
``location.address.state`` field is ``"NJ"``. The code also stores
the calculated distance in the ``distance`` field of the output
documents.

.. io-code-block::
   :copyable: true

   .. input:: /code-examples/tested/csharp/driver/Aggregation/Builders/GeoNear.snippet.geo-near-min.cs
      :language: csharp
      :category: usage example

   .. output:: /code-examples/tested/csharp/driver/Aggregation/Builders/OutputFiles/GeoNearMinOutput.txt
      :visible: false
      :language: json
