```mermaid
sequenceDiagram
  participant TIBCO
  participant IT011-22
  participant gateway as SAP GATEWAY
  participant s3 as STAGE THREE
  participant REACTION
%% activate TIBCO

  activate IT011-22
  TIBCO -->> IT011-22: TestResult_GUID16.json
%% deactivate TIBCO
  activate gateway
  gateway ->> IT011-22: /sftp/tibco/production
  gateway ->> s3: /api/v1/batches
  activate s3
  note right of gateway: articolo, pianoControllo, dataInizioValidita, lotto, dimensioneLotto, linea, dataCreazione
  alt Material in S3
    alt Production Process in S3
      alt Control Plan in S3
        alt Control Plan approved
         opt Batch NOT in S3
           s3 ->> s3: Batch creation
         end
         s3 ->> gateway: 201 :created { id: <batch_id> }
        else Control Plan NOT approved
          s3 ->> gateway: 423 :locked { object: 'control plan', code: 'pianoControllo' }
          note left of gateway: File archived for manual reprocessing .<br />Notification of unapproved data.
        end
      else Control Plan NOT in S3
        s3 ->> gateway: 404 :not_found { object: 'control plan', code: 'pianoControllo' }
        note left of gateway: File archived for manual reprocessing .<br />Notification of missing data.
      end
    else Production Process NOT in S3
      s3->>gateway: 404 :not_found { object: 'process' }
      note left of gateway: File archived for manual reprocessing .<br />Notification of missing data.
    end
  else Material NOT in S3
    s3->>gateway: 404 :not_found { object: 'material' }
    note left of gateway: File archived for manual reprocessing .<br />Notification of missing data.
  end
  deactivate s3  
  gateway ->> s3: /api/v1/parameter_values
  activate s3
  note right of gateway: batch_id, codice, risultato, dataAggiornamento, operatore***
  alt Parameter Value in S3
    alt Parameter Value updated
      s3->>s3: Parameter Value update
      s3->>gateway: 204 :no_content
    else Parameter Value NOT updated
       s3->>gateway: 200 :ok
    end
  else Parameter Value NOT in S3
      s3->>s3: Parameter Value creation
      s3->>gateway: 201 :created { id: <parameter_value_id> }
  end
  deactivate s3
  gateway ->> REACTION: /api/v1/batches
  activate REACTION
  note right of gateway: dimensioneLotto, linea, dataCreazione
  REACTION->>gateway: 200 :ok
  deactivate REACTION
  deactivate gateway

  deactivate IT011-22

 

```
