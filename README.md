# Data Leak Worksheet

## Incident Summary

A sales manager shared access to a folder of internal-only documents with their team during a meeting. The folder contained files associated with a new product that has not been publicly announced. It also included customer analytics and promotional materials.

After the meeting, the manager **did not revoke access** to the internal folder, but warned the team to wait for approval before sharing the promotional materials with others.

During a video call with a business partner, a member of the sales team forgot the warning from their manager. The sales representative intended to share a link to the promotional materials so that the business partner could circulate the materials to their customers. However, the sales representative **accidentally shared a link to the internal folder** instead.

Later, the business partner posted the link on their company's social media page assuming that it was the promotional materials.

---

## Control

**Least Privilege**

---

## Issue(s)

> **What factors contributed to the information leak?**

El incidente ocurrió porque el gerente **no revocó el acceso** a la carpeta interna después de la reunión. Además, el representante de ventas compartió accidentalmente un enlace a la **carpeta interna completa** en lugar de los materiales promocionales.

---

## Review

> **What does NIST SP 800-53: AC-6 address?**

El control NIST SP 800-53: AC-6 aborda la necesidad de proporcionar a los usuarios solo el **acceso y la autorización mínimos** requeridos para completar una tarea. Esto se logra aplicando procesos y roles para evitar que un usuario opere con niveles de privilegios más altos de lo necesario.

---

## Recommendation(s)

> **How might the principle of least privilege be improved at the company?**

- Restringir el acceso a los recursos confidenciales según la función del usuario.
- Revocar automáticamente el acceso a la información después de un período de tiempo.

---

## Justification

> **How might these improvements address the issues?**

Revocar el acceso automáticamente habría eliminado los permisos del representante de ventas después de la reunión, mitigando el error humano. A su vez, restringir los permisos mediante roles habría impedido el intercambio externo no autorizado de toda la carpeta de productos.

---

## Security Plan Snapshot

The NIST Cybersecurity Framework (CSF) uses a hierarchical, tree-like structure to organize information. From left to right, it describes a broad security function, then becomes more specific as it branches out to a category, subcategory, and individual security controls.

| Function | Category | Subcategory | Reference(s) |
|----------|----------|-------------|---------------|
| **Protect** | PR.DS: Data Security | PR.DS-5: Protections against data leaks | NIST SP 800-53: AC-6 |

---

## NIST SP 800-53: AC-6

NIST developed SP 800-53 to provide businesses with a customizable information privacy plan. It's a comprehensive resource that describes a wide range of control categories.

### AC-6 — Least Privilege

**Control:**

> Only the minimal access and authorization required to complete a task or function should be provided to users.

**Discussion:**

> Processes, user accounts, and roles should be enforced as necessary to achieve least privilege. The intention is to prevent a user from operating at privilege levels higher than what is necessary to accomplish business objectives.

**Control Enhancements:**

1. Restrict access to sensitive resources based on user role.
2. Automatically revoke access to information after a period of time.
3. Keep activity logs of provisioned user accounts.
4. Regularly audit user privileges.
