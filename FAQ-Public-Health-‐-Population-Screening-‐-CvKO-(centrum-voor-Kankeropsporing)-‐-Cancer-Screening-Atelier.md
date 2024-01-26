FAQ
1. HL7 FHIR Implementation Guide: Public Health: https://www.ehealth.fgov.be/standards/fhir/public-health/artifacts.html#2
2. Github: https://github.com/hl7-be/public-health
3. Use of security label 
    "resource": {
      "resourceType": "CarePlan",
      "id": "plan1",
      "meta": {
        "profile": [ "https://www.ehealth.fgov.be/standards/fhir/public-health/StructureDefinition/be-populationscreening-plan" ],
        "security": [ {
          "system": "https://www.apps.vitalink-services.be",
          "code": "PUBLIC_HEALTH",
          "display": "Public Health"
        } ]
      },
