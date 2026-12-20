If you port custom modules to Odoo 20, security is where most of your time goes. `ir.model.access.csv` and `ir.rule` are gone, replaced by one model: `ir.access`.

I read the Odoo 20.0 source (`odoo/addons/base/models/ir_access.py`, the ORM's `_access_domain`, and the `upgrade_code` script) to write this, so every rule below is what the code actually does, with real lines from Odoo's own modules as examples.

> 📄 Short on time? The free [Odoo 17 → 20 Breaking Changes Cheat Sheet](https://ezyera.gumroad.com/l/odoo-breaking-changes) has this on one page. Full migration notes: [ezyera-dev/odoo-20-migration-notes](https://github.com/ezyera-dev/odoo-20-migration-notes).

## 1. One model, two kinds of lines

Every `ir.access` record has a model, an operation, an optional group and an optional domain. Odoo classifies each line automatically:

| Line has… | Kind | Meaning |
|---|---|---|
| a group | **permission** | Users in that group may do the operation on records matching the domain |
| no group | **restriction** | *Everyone* is limited to records matching the domain |

That's the whole mental model. Old ACLs and group rules both become **permissions**; old global rules become **restrictions**.

## 2. How Odoo decides (straight from the ORM)

For a given model and operation, the ORM collects the lines that apply to the current user (their groups, plus all group-less lines) and builds one domain:

```
(permission 1 OR permission 2 OR …) AND (restriction 1 AND restriction 2 AND …)
```

Three consequences worth remembering:

- **No matching permission = no access at all.** An empty OR is false, so a user needs at least one permission line for that operation.
- **Permissions add up.** If one of your groups has a permission with an empty domain, that user sees *all* records, whatever other permissions say.
- **Restrictions always apply**, to every user. Only superuser/`sudo()` bypasses them.

## 3. The file format

`security/ir.access.csv`, loaded from your manifest like the old CSV:

```csv
id,name,model_id,group_id/id,operation,domain
```

- `model_id` is the **model name** (`sale.order`), not `model_sale_order`.
- `group_id/id` is the group's XML ID; leave it empty for a restriction.
- `operation` is a combination of `c` (create), `r` (read), `u` (update/write), `d` (delete) **in that order**: `crud`, `cru`, `ru`, `r`, `cud`… (Odoo defines all 15 combinations as a selection, so `urc` is invalid).
- `domain` is optional; empty means all records. You can use `user`, `time`, `company_id` and `company_ids`.

## 4. Translating your old security, pattern by pattern

### Plain ACL → permission without domain

```csv
# Before (ir.model.access.csv)
access_vehicle_service_manager,vehicle.service manager,model_vehicle_service,group_service_manager,1,1,1,1

# After (ir.access.csv)
access_vehicle_service_manager,vehicle.service manager,vehicle.service,my_module.group_service_manager,crud,
```

A real one from Sales:

```csv
access_account_analytic_account_salesman,account_analytic_account salesman,account.analytic.account,sales_team.group_sale_salesman,cru,
```

### ACL + group rule → permission with domain

Before, you needed an ACL line *and* an `ir.rule` for "users see only their own records". Now it's one line:

```csv
access_vehicle_service_user_own,Own services only,vehicle.service,my_module.group_service_user,cru,"[('user_id', '=', user.id)]"
```

Because permissions add up, giving the manager group its own `crud` line with no domain still lets managers see everything.

### Global rule → restriction

Multi-company rules are the classic case. Base Odoo's own partner bank rule is a group-less line:

```csv
res_partner_bank_rule,Partner bank company rule,res.partner.bank,,crud,"['|', ('company_id', 'parent_of', company_ids), ('company_id', '=', False)]"
```

Every user, whatever their groups, only gets bank accounts of their allowed companies.

### Line models → the new `access` operator

This one has no clean equivalent before 20. A domain condition can now say "the user must have access to the related record":

```csv
sale_order_line_rule_portal,Portal Sales Orders Line,sale.order.line,base.group_portal,r,"[('order_id', 'access', 'read')]"
```

Portal users can read an order line exactly when they can read its order. No more copying the parent's domain into the child's rule and keeping them in sync. Accounting uses it the same way for journal items (`[('move_id', 'access', 'read')]`).

The value must be `read`, `write`, `create` or `unlink`, and it only works on `many2one` fields and `id`.

## 5. Let `upgrade_code` do the first pass

```bash
./odoo-bin upgrade_code --addons-path=/path/to/your/addons
```

The script `19.4-00-ir-access.py` (the feature first shipped in the 19.4 online release) generates `ir.access.csv` from your old files:

- operations an ACL grants without any rule → a permission with no domain;
- operations restricted by a group rule → a permission with the rule's domain, attached to the right group;
- global rules → restrictions.

It logs a **WARNING** for cases it only partly handles. The important one: an ACL in one group with *no* rules, combined with domain rules in another group. In the old system that could give some users all records; read it carefully, because the meaning may change. It also warns about group rules that had no matching ACL (they never did anything). Read every warning before you trust the output.

## 6. Gotchas I'd check in every module

1. **A forgotten empty-domain permission** on a broad group (like `base.group_user`) silently overrides all your careful domains for that group.
2. **Restrictions hit admins too.** A wrong global domain locks everyone out, not just normal users. Test as admin *and* as a normal user.
3. **`sudo()` skips everything.** That hasn't changed, but it matters more now that one file holds all your security.
4. **Standard lines are customised by copy.** In the UI, customising a standard access archives the original and edits a copy, so your change survives module updates.
5. **Line models:** replace duplicated parent domains with `('parent_id', 'access', 'read')` and delete the old copy.

## Checklist

- [ ] Run `upgrade_code`, then read every WARNING in its log
- [ ] Remove `ir.model.access.csv` and rule XML from the manifest; add `security/ir.access.csv` after your groups file
- [ ] Look for empty-domain permissions on broad groups
- [ ] Turn copied parent domains into `access` conditions
- [ ] Test each role as a real user: list views, opening a record, create, edit, delete
- [ ] Test multi-company with a user who has only one company allowed

---

**More from EzyEra**
- 📄 [Free one-page Odoo 17 → 20 breaking changes cheat sheet](https://ezyera.gumroad.com/l/odoo-breaking-changes)
- 🔍 [Security Risk Auditor](https://apps.odoo.com/apps/modules/20.0/ezyera_security_auditor) (free Odoo 20 app): finds risky ir.access lines and shows who can see what
- 🛡️ [Odoo 20 Security Migration Pack](https://ezyera.gumroad.com/l/odoo20-security-pack): converter script with risk report, 15 ir.access patterns, test checklist ($9)
- 💻 [GitHub: odoo-20-migration-notes](https://github.com/ezyera-dev/odoo-20-migration-notes)
- 🎯 [Odoo Developer Interview Kit (v17–v20)](https://ezyera.gumroad.com/l/odoo-interview-kit): 150 questions with answers, including Odoo 20 security. Code **ODOO20** = 25% off until 15 Jan.

Which part of the move to `ir.access` caused you the most trouble? Tell me in the comments.

*Not affiliated with Odoo S.A.*
