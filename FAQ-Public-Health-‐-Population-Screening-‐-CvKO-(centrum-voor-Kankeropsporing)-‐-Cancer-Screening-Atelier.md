FAQ
1. HL7 FHIR Implementation Guide: Public Health: https://www.ehealth.fgov.be/standards/fhir/public-health/artifacts.html#2
2. Github: https://github.com/hl7-be/public-health
3. Use of security label: each FHIR resources sent to Vitalink should have a security label. This way Vitalink can ensure the correct usage of the resource based on the rules behind the security label defined by the business owner.
{
 "resourceType": "CarePlan",
 "meta": {
  "security": [
    {
      "system": "https://www.apps.vitalink-services.be",
      "code": "PUBLIC_HEALTH",
      "display": "Public Health"
     }
    ]
    }
  }

