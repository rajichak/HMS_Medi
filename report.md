# HMS Medico bug report: first patient-list page is labeled zero

**Page:** `https://hms-medico-77w5.vercel.app/#patients`  
**Reproduced:** 10 December 2026 in an Edge InPrivate window; no credentials were entered.

## Reproduction steps

1. Open the public HMS Medico URL in Edge InPrivate.
2. Select **Patients** in the left navigation.
3. Check the list footer. It reports **676 records · Page 0**, with **Previous** disabled and **Next** enabled.
4. Select **Next** once. The footer changes to **Page 1** and Previous becomes enabled.

## Expected behaviour

The first page should be labeled **Page 1** (or “Page 1 of N”), then advance to **Page 2** after selecting Next. Internal zero-based indexing should not be shown as a user-facing page number.

## Actual behaviour

The initial page is labeled **Page 0** even though it contains the first set of patient results and Previous is disabled. After one Next action it is labeled **Page 1**. This is a one-page numbering offset at the start of the list.

## Impact

Staff may misread the page position while locating a patient, relaying a result, or following instructions from a colleague. The 676-record list makes page references useful during routine work. This is a usability defect rather than a data-integrity failure; pagination still advances.

**Evidence note:** Reproduced on the public page in a clean InPrivate session. No patient names or contact details are included.
