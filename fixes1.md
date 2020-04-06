# Ext: Missing Authentication Can Lead to DoS

l1.js:158

```
//XXX in JS is it better to compare strings or objects?
if (l2_peers[msg.l2].gw.name == p.name) {
  delete l2_peers[msg.l2];
}
```

# Persistent XSS in Search Results

in search.js:27

```
function is_accepted_result(str) {
  var proto = str.substr(0, str.indexOf(':'));
  switch (proto) {
    case "http":
    case "https":
      return true;
    default:
      return false;
  }
}
```

in search.js:47
```
if(is_accepted_result(e)) {
  a.href = e;
  a.textContent = e;
  li.appendChild(a);
  ol.appendChild(li);
}
```

# HTTP Parameter Pollution in Search

in l2.js:178

```
case 'search':
  log(m);
  let q = encodeURIComponent(m.q);
  let l = encodeURIComponent(m.l);
  resp_google_search_l2(l2, q, l);
  break;
```
