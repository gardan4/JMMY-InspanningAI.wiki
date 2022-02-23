#  **Mediapipe Face Mesh**
Tijdens het casusproject wordt o.a. gebruikt gemaakt van de Face Mesh AI die is vrijgegeven door de ontwikkelaar, Mediapipe.

"MediaPipe Face Mesh is een gezichtsgeometrie-oplossing die 468 3D-gezichtsoriëntatiepunten in realtime schat, zelfs op mobiele apparaten. Het maakt gebruik van machine learning (ML) om de 3D-oppervlaktegeometrie af te leiden, waarbij slechts een enkele camera-invoer nodig is zonder dat een speciale dieptesensor nodig is. Door gebruik te maken van lichtgewicht modelarchitecturen in combinatie met GPU-versnelling door de hele pijplijn, levert de oplossing realtime prestaties die essentieel zijn voor live-ervaringen."


**ML-pipeline**

ML-pipeline bestaat uit 2 realtime deep neural netwerkmodellen die samenwerken. Ten eerste is er een sensor die gezichtslocaties/coördinaten berekent. En ten tweede is er een 3D-gezichtsoriëntatiemodel die de gezichtsgeometrie voorspelt op basis van regressie.
Deze werken samen en vormen de AI die gezichtsdetectie mogelijk maken.
