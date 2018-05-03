Some public cloud system require some pods to have more privileges than they are given by default through the role manifest and helm chart generated for it.

This document specifies a number of changes to the generated helm charts which will allow operators to perform scriptable extensions of the default privileges as needed.

----

The basics of the change are to provide operators with new keys in the `values.yaml` they can edit. In their default state the chart will simply use the security context generated from the manifest (SCM). When edited the chart will use the SCM and merge the operator information into it.

* `values.yaml` is extended with keys of the form `sizing.<rolename>.capabilities`.
   The key is of type list, taking the operator-defined set of capabilities, or `ALL`.

* When capabilities are added to the key for a role they are merged by the role's template intos its SCM. This is done by changing the originally emitted SCM according to the following rules:

1. When the original SCM is
   ```
      - securityContext:
          privileged: true
   ```
   no merging is necessary, because that role is already at the highest possible privilege. Fissile will keep emitting the original SCM.

1. When the original SCM is
   ```
      - securityContext: ~
   ```
   i.e. `nil` any capabilities added can be taken as-is, mostly. If `ALL` is used the form above has to be used. As such fissile will emit
   ```
   {{ if has .Values.sizing.<role>.capabilities ALL -}}
         - securityContext:
             privileged: true
   {{- end }}
   {{ if not (has .Values.sizing.<role>.capabilities ALL) -}}
         - securityContext:
             capabilities:
               add: {{ .Values.sizing.<role>.capabilities }}
   {{- end }}
   ```
   as the new form of SCM.

1. And when the SCM is a list of capabilities itself, i.e.
   ```
      - securityContext:
          capabilities:
            add:
            - <<role manifest cap 1>>
   ```
   fissile is changed to emit
   ```
   {{ if has .Values.sizing.<role>.capabilities ALL -}}
         - securityContext:
             privileged: true
   {{- end }}
   {{ if not (has .Values.sizing.<role>.capabilities ALL) -}}
         - securityContext:
             capabilities:
               add:
               - <<role manifest cap 1>>
               (...)
               {{- range .Values.sizing.<role>.capabilities }}
               - .
               {{- end }}
   {{- end }}
   ```

Notes:
- As specified the operator-provided capabilities in the `values.yaml` have to be all uppercase. The templates will not accept mixed-case, nor lower-case. This is different from the manifest where capabilities can be specified in any case, with fissile converting to the all-uppercase form.

- There is no need to check if the manifest capabilities contain `ALL`. This was already done by fissile, bringing us to case 2 above.

- The function `has` is a sprig list function. It checks if the 2nd argument is an element of the 1st argument, the list.

- The merge operation makes use of the indented yaml syntax for lists to use range for list concatenation as sprig does not have a function for that list operation. Note, doing it this way we have to live with the possibility of duplicates in the resulting list. As long as kube is fine with that it should be ok.
