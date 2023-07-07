```mermaid
sequenceDiagram
  participant TIBCO
  participant IT011-22
  participant gateway as SAP GATEWAY
  participant s3 as STAGE THREE

  activate IT011-22
  TIBCO -->> IT011-22: TestList_GUID16.json
  activate gateway
  gateway ->> IT011-22: /sftp/tibco/production
  gateway ->> s3: /api/v1/control_plans
  activate s3
  note right of gateway: id, pianoControllo, dataInizioValidita
  opt Control Plan NOT in S3
    s3 ->> s3: Control Plan creation
  end
  s3 ->> gateway: 201 :created { id: <control_plan_id> }

  deactivate s3  
  loop For each JSON object in /test/materiale/item
    gateway ->> s3: /api/v1/control_plans/:control_plan_id/materials
    activate s3
    note right of gateway: articolo
    alt Material in S3
      opt OBJECT NOT in S3
        s3 ->> s3: OBJECT creation
      end
      s3 ->> gateway: 201 :created { id: <material_id> }
    else Material NOT in S3
      s3->>gateway: 404 :not_found { object: 'material', code: <articolo> }
      note left of gateway: File archived for manual reprocessing.<br />Notification of missing data.
    end
  end
  deactivate s3
  loop For each JSON object in /test/dettagli/item with limiteSpecifica matching numerical range
    gateway ->> s3: /api/v1/control_plans/:control_plan_id/items
    activate s3
    note right of gateway: codice, descrizione, udm, operazione, limitiSpecifica
        alt Process Phase in S3
      opt Parameter NOT in S3
        s3 ->> s3: Parameter creation
      end
      opt Control Plan Item NOT in S3
        s3 ->> s3: Control Plan Item creation
      end
      s3 ->> gateway: 201 :created { id: <control_plan_item_id> }
rect rgb(200, 150, 255)
note right of s3: limite upò essere aggiornato???
end
    else Process Phase NOT in S3
     s3->>gateway: 404 :not_found { object: 'production phase', code: <operazione> }
     note left of gateway:  File archived for manual reprocessing.<br />Notification of missing data.
    end
  end


  deactivate s3

  deactivate gateway

  deactivate IT011-22

 

```
