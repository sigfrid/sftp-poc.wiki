```mermaid
sequenceDiagram
  participant TIBCO
  participant IT011-22
  participant gateway as SAP GATEWAY
  participant s3 as STAGE THREE
%%  participant REACTION
%% activate TIBCO

  activate IT011-22
  TIBCO -->> IT011-22: TestList_GUID16.json
%% deactivate TIBCO
  activate gateway
  gateway ->> IT011-22: /sftp/tibco/production
  gateway ->> s3: /api/v1/control_plans
  activate s3
  note right of gateway: id, pianoControllo, versionePiano, [articolo]
  alt Material in S3
    alt Control Plan in S3
      s3->>gateway: 200 :ok
    else Control Plan NOT in S3
      s3->>s3: Control Plan creation
      s3->>gateway: 201 :created { id: <control_plan_id> }
    end
  else Material NOT in S3
   s3->>gateway: 404 :not_found { object: 'material', code: <articolo> }
   note left of gateway: File archived for manual reprocessing .<br />Notification of missing data.
  end
  deactivate s3  
  gateway ->> s3: /api/v1/control_plans/:control_plan_id/items
  activate s3
  note right of gateway: codice, descrizione, udm, operazione, limitiSpecifica
  alt Phase in S3
    alt Item in S3
      s3->>gateway: 200 :ok
    else Item NOT in S3
      alt Parameter NOT in S3
        s3->>s3:Parameter creation
      end
      s3->>s3: Control Plan Item creation
      s3->>gateway: 201 :created { id: <control_plan_item_id> }
    end
  else Phase NOT in S3
   s3->>gateway: 404 :not_found { object: 'phase', code: <phase> }
   Note left of gateway:  File archived for manual reprocessing .<br />Notification of missing data.
  end


  deactivate s3

  deactivate gateway

  deactivate IT011-22

 

```
