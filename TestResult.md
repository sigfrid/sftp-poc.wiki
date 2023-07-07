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
  par
    gateway ->> s3: /api/v1/batches
    activate s3
    note right of gateway: articolo, pianoControllo, dataInizioControllo, lotto, dimensioneLotto, linea, dataCreazione
rect rgb(200, 150, 255)
note right of s3: dataInizioControllo???
end
    alt Material in S3
      alt Production Process in S3
        alt Control Plan in S3
          alt Control Plan approved
           opt Batch NOT in S3
             s3 ->> s3: Batch creation
           end
           s3 ->> gateway: 201 :created { id: <batch_id> }
          else Control Plan NOT approved
            s3 ->> gateway: 423 :locked { object: 'control plan', code: pianoControllo }
            note left of gateway: File archived for manual reprocessing .<br />Notification of unapproved data.
          end
        else Control Plan NOT in S3
          s3 ->> gateway: 404 :not_found { object: 'control plan', code: pianoControllo }
          note left of gateway: File archived for manual reprocessing .<br />Notification of missing data.
        end
      else Production Process NOT in S3
        s3->>gateway: 404 :not_found { object: 'process', code: linea }
        note left of gateway: File archived for manual reprocessing .<br />Notification of missing data.
      end
    else Material NOT in S3
      s3->>gateway: 404 :not_found { object: 'material', code: articolo }
      note left of gateway: File archived for manual reprocessing .<br />Notification of missing data.
    end
    deactivate s3
    loop For each JSON object in /testResult/dettagli/item
      gateway ->> s3: /api/v1/batches/:batch_id/parameter_values
      activate s3
      note right of gateway: codice, risultato, dataAggiornamento, operatore
rect rgb(200, 150, 255)
note right of s3: operatore???
end
      opt Parameter Valuen NOT in S3
        s3 ->> s3: Parameter Value creation
      end
      opt Parameter Valuen in S3 with different recorded_on (dataAggiornamento)
        s3 ->> s3: Parameter Value update
      end
      s3 ->> gateway: 201 :created { id: <control_plan_item_id> }
    end
    deactivate s3
  and
    gateway ->> REACTION: /api/v1/batches
    activate REACTION
    note right of gateway: dimensioneLotto, linea, dataCreazione
    REACTION ->> gateway: 200 :ok
    deactivate REACTION
  end

  deactivate gateway
  deactivate IT011-22
```
