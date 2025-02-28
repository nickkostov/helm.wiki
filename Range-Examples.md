When using the external secret operator you will have to describe probably a lot of secrets here is how you can do that with one template:

```yaml
{{- range .Values.secrets }}
{{- if .create }}
---
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: externalsecret-{{ .name }}
  labels:
    {{- include "chart-test.labels" $ | nindent 4 }}
spec:
  refreshInterval: 12h
  secretStoreRef:
    kind: ExternalSecret
    name: {{ .secretStoreRef }}
  data:
  {{- range .data }}
  - secretKey: {{ .secretKey }}
    remoteRef:
      key: {{ .remoteRef.key }}
      property: {{ .remoteRef.property }}
      conversionStrategy: Default
      decodingStrategy: None
      metadataPolicy: None
  {{- end }}
{{- end }}
{{- end }}
```

The resulting values.yaml will be: 

```yaml
secrets:
  - name: db-credentials
    create: true
    secretStoreRef: "aws-secrets"
    data:
      - secretKey: DB_PASSWORD
        remoteRef:
          key: "database-secrets"
          property: "password"
      - secretKey: DB_STRING
        remoteRef:
          key: "database-secrets"
          property: "password"
          
  - name: api-token
    create: true
    secretStoreRef: "vault-secrets"
    data:
      - secretKey: API_KEY
        remoteRef:
          key: "api-service"
          property: "token"

  - name: unused-secret
    create: false  # This will be skipped
```




