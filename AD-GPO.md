AD commands:

`Move-ADobject 'CN=harrison.northrup,OU=Test OU,DC=harrison,DC=local' -TargetPath 'OU=Software Deploy,DC=harrison,DC=local'`

`Remove-ADORganizationalUnit -Identity 'OU=Test OU,DC=harrison,DC=local'`

`get-ADOrganizationalUnit -Identity "OU=Test OU,DC=harrison,DC=local" | set-ADOrganizationalUnit –ProtectedFromAccidentalDeletion $false`

`Remove-ADOrganizationalUnit -Identity "OU=Test OU,DC=harrison,DC=local"`
