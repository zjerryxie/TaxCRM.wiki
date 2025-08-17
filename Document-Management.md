Centralized Storage: Organizes client documents (W-2s, 1099s, receipts).
Auto-Categorization: Tags uploaded files by type (e.g., "Income," "Deductions").

# Document Management System

## Architecture
```mermaid
graph TD
    A[Client Upload] --> B(Secure Storage)
    B --> C[OCR Processing]
    C --> D[Data Extraction]
    D --> E[Tax Form Mapping]
    E --> F[Database Integration]
    F --> G[Client Portal]
```

## Core Features
### 1. Secure Document Upload
#### Supported Formats:

* PDF (Scanned/Text-based)
* JPG/PNG (Mobile photos)
* Excel (1099 templates)

#### Technical Implementation:
```python
# controllers/documents.py
def upload():
    form = SQLFORM(
        db.client_documents,
        fields=['file', 'doc_type', 'year'],
        upload=URL('download')
    )
    if form.process().accepted:
        # Async processing
        scheduler.queue_task(
            'process_document', 
            [form.vars.id],
            timeout=300
        )
        return response.json({'status': 'queued'})
```
### 2. Automated Classification
#### Document Types Recognized:

Document	|Key Fields Extracted|
----------------|--------------------|
W-2	| Box 1 (Wages), Box 2 (Federal Tax)|
1099-INT |	Box 1 (Interest), Payer Info|
1098	| Mortgage Interest|

#### Machine Learning Model:

```bash
# Train with:
python train_classifier.py --data documents/training_set/ --model resnet50
```

#### Database Schema
```sql
CREATE TABLE client_documents (
    id INT AUTO_INCREMENT,
    user_id INT REFERENCES auth_user(id),
    doc_type ENUM('W-2','1099-INT','1099-MISC','1098','OTHER'),
    file_path VARCHAR(255),
    extracted_data JSON,
    verification_status ENUM('pending','verified','rejected'),
    created_at DATETIME,
    processed_at DATETIME,
    PRIMARY KEY (id),
    INDEX (user_id, doc_type)
);
```

### Workflow
#### 1. Upload Phase
```javascript
// Frontend handling
document.getElementById('file-upload').addEventListener('change', (e) => {
    if (e.target.files[0].size > 25 * 1024 * 1024) {
        alert('Max file size: 25MB');
    }
});
```
#### 2. Processing Phase
```python
# models/document_processor.py
def process_w2(file_path):
    import pytesseract
    from PIL import Image
    
    text = pytesseract.image_to_string(Image.open(file_path))
    return {
        'wages': extract_box(text, 'W-2_Box_1'),
        'fed_tax': extract_box(text, 'W-2_Box_2')
    }
```
#### 3. Verification Phase
```html
<!-- Verification UI -->
<div class="doc-verification">
    <img src="{{=document_url}}">
    <div class="extracted-data">
        <p>Wages: <input value="{{=extracted.wages}}"></p>
        <button class="verify-btn">Confirm</button>
    </div>
</div>
```
### Security Protocol
#### 1. Encryption:
```python
from cryptography.fernet import Fernet
key = current.config.get('storage.encryption_key')
cipher_suite = Fernet(key)
encrypted_data = cipher_suite.encrypt(file_data)
```
#### 2. Access Control:
```python
# In models/db.py
db.client_documents._common_filter = lambda query: (
    db.client_documents.user_id == auth.user_id
)
```

### Integration Points
#### 1. Tax Form Prefill:
 
```javascript
// Auto-fill 1040 form
function prefillFromDocument(docData) {
    $('#form-wages').val(docData.wages);
    $('#form-fed-tax').val(docData.fed_tax);
}
```

#### 2. Audit Trail:
```python
db.audit_log.insert(
    user_id=auth.user.id,
    action='document_upload',
    document_id=form.vars.id,
    ip_address=request.env.remote_addr
)
```

### Roadmap
Feature	| Status |	Target Release |
--------|--------|---------------------|
Multi-page PDF Support	|✅ Live	|v1.2|
Handwritten Recognition	|🟡 Beta	|v1.3|
Auto-Correction System	|❌ Planned	|v2.0|
IRS e-File Integration	|❌ Planned	|v2.1|
