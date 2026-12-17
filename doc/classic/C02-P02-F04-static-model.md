# C02-P02-F04 — 静态模型复现记录

固定 Go1.23.4 源码的只读 Python 研究模型。初始研究脚本两次 Python 语法错误后纠正，未触发 Go 或修改任何项目文件；下列为双机实际成功模型。读取固定根与 x go.mod、历史模块日志、缓存 .mod 和 sum；不执行 Go、不写文件。该简化 parser 仅适用于本项目固定文本的 require/go/module/toolchain，非 Go 通用语法解析器，主模块无 exclude，根仅固定本地 replace，x 无 replace。只加载固定缓存，不扩展到未要求的全 universe。主模块版本优先语义与外部版本 semver 选择分别处理；本次已对根原生图边集合精确校准。模块版本节点的无 go 指令视为 unpruned；虚拟 go/toolchain 无外部校验；使用 Go 1.21 strict go edge。历史选择对比不含虚拟节点。模型不执行真实 Go 包加载或模块校验。

```python
from pathlib import Path
import json,hashlib,base64,re,shlex,collections,urllib.parse,urllib.request
r=Path('/srv/sentinelx-workspace/projects/flux-panel-classic')
q=r/'C02-P02-F03/A-F03'
src=q/'source/go-gost'
cache=q/'modcache/cache/download'
def esc(p):return ''.join('!'+c.lower() if c.isupper() else c for c in p)
def modhash(b):return 'h1:'+base64.b64encode(hashlib.sha256((hashlib.sha256(b).hexdigest()+'  go.mod\n').encode()).digest()).decode()
def modparse(b):
 name=None;gv=None;tool=None;req=[];block=False
 for raw in b.decode().splitlines():
  # Fixed files are line-oriented; quoted paths supported, comments outside quoted paths.
  l=raw.split('//',1)[0].strip()
  if not l:continue
  a=shlex.split(l)
  if block:
   if a==[')']:block=False;continue
   assert len(a)==2,(name,l)
   req.append((a[0],a[1]));continue
  if a[0]=='module':name=a[1]
  elif a[0]=='go':gv=a[1]
  elif a[0]=='toolchain':tool=a[1]
  elif a[0]=='require':
   if a[1:]==['(']:block=True
   else:
    assert len(a)==3,(name,l);req.append((a[1],a[2]))
 assert name and not block
 return name,gv,tool,req
def gver(v):return tuple(int(x) for x in v.split('.')[:3]) if v else ()
def ge(v,minv):return gver(v)>=gver(minv)
def name(t):return t[0]+('@'+t[1] if t[1] else '')
def pair(s):return tuple(s.rsplit('@',1)) if '@' in s else (s,'')
def pseudo(t):return t[0] in ('go','toolchain')
def sums(p):
 out={}
 for l in p.read_text().splitlines():
  m,v,h=l.split();k=(m,v)
  assert k not in out or out[k]==h
  out[k]=h
 return out
rsum=sums(src/'go.sum');xsum=sums(src/'x/go.sum');oldsum=sums(r/'C02-P02-F02/A-F02/source/go-gost/x/go.sum')
def historical(p):
 d=json.JSONDecoder();raw=p.read_text();o={}
 while raw.strip():
  raw=raw.lstrip();j,i=d.raw_decode(raw);raw=raw[i:]
  if 'Version' in j:o[j['Path']]=j['Version']
 return o
histroot=historical(r/'C02-P02/logs/root-modules.log');histx=historical(r/'C02-P02/logs/x-modules.log')
meta={};missfetch={}
def getmod(t):
 if t in meta:return meta[t]
 p,v=t;f=cache/esc(p)/'@v'/(esc(v)+'.mod')
 if f.is_file():b=f.read_bytes();origin='cache'
 else:
  missfetch[t]='cache absent';return None
 mod,gv,tool,req=modparse(b)
 assert mod==p,(t,mod)
 h=modhash(b);expected=[s[(p,v+'/go.mod')] for s in [rsum,xsum] if (p,v+'/go.mod') in s]
 if expected:assert all(i==h for i in expected),(t,h,expected)
 meta[t]=(gv,req,h,hashlib.sha256(b).hexdigest(),origin,'sum-anchor' if expected else 'no-anchor')
 return meta[t]
def graph(kind, old=False):
 mod=src/'go.mod' if kind=='root' else (r/'C02-P02-F02/A-F02/source/go-gost/x/go.mod' if old else src/'x/go.mod')
 main,gv,tool,req=modparse(mod.read_bytes())
 roots=req+[('go',gv)]+([('toolchain',tool)] if tool else [])
 edge={( (main,''),t) for t in roots}
 seen=set();loaded=set();unknown=set();unpruned=set();todo=collections.deque((t,False) for t in roots)
 while todo:
  t,u=todo.popleft()
  if (t,u) in seen:continue
  seen.add((t,u));loaded.add(t)
  if u:unpruned.add(t)
  path,v=t
  if pseudo(t):
   gv=None;req=[('toolchain','go'+v)] if path=='go' and ge(v,'1.21') else []
   # synthetic summary uses pruned zero value? no expansion matters: toolchain leaf always.
   pflag=True
  elif kind=='root' and path=='github.com/go-gost/x':
   _,gv,_,req=modparse((src/'x/go.mod').read_bytes());pflag=not ge(gv,'1.17')
   if ge(gv,'1.21'):req=req+[('go',gv)]
  else:
   data=getmod(t)
   if data is None:unknown.add(t);continue
   gv,req,*_=data;pflag=not ge(gv,'1.17')
   if ge(gv,'1.21'):req=req+[('go',gv)]
  for dest in req:
   edge.add((t,dest))
   if u or pflag:todo.append((dest,True))
 nodes={z for a,b in edge for z in [a,b]}
 return dict(main=(main,''),roots=set(roots),edges=edge,nodes=nodes,loaded=loaded,unpruned=unpruned,unknown=unknown)
def summary(g,kind):
 sums=rsum if kind=='root' else (xsum if g is not xold else oldsum);hist=histroot if kind=='root' else histx
 external={t for t in g['nodes'] if t[1] and not pseudo(t) and not(kind=='root' and t[0]=='github.com/go-gost/x')}
 required={t for t in g['loaded'] if t in external}
 missing={t for t in required if (t[0],t[1]+'/go.mod') not in sums}
 selected_nodes={t for t in external if hist.get(t[0])==t[1]}
 # max independently check via semver; pseudo excluded.
 def key(v):
  m=re.fullmatch(r'v(\d+)\.(\d+)\.(\d+)(?:-([^+]+))?(?:\+.*)?',v)
  assert m,v
  a,b,c,pre=m.groups()
  return (int(a),int(b),int(c),pre is None,tuple((0,int(i)) if i.isdigit() else (1,i) for i in pre.split('.')) if pre else ())
 versions=collections.defaultdict(list)
 for p,v in g['nodes']:
  if v and p not in ('go','toolchain',g['main'][0]):versions[p].append(v)
 selected={p:max(vs,key=key) for p,vs in versions.items()}
 # go/toolchain virtual not in historical log or compare separately
 return dict(graph_edges=len(g['edges']),nodes=len(g['nodes']),external_count=len(external),loaded_external=len(required),unpruned_external=len(required&g['unpruned']),pruned_leaf_external=len(external-required),selected_external=len(selected_nodes),lower_or_nonselected=len(external-selected_nodes),missing_required=len(missing),missing_selected=sum(hist.get(p)==v for p,v in missing),missing_lower=sum(hist.get(p)!=v for p,v in missing),unknown=[name(t) for t in sorted(g['unknown'])],selected_added=sorted(set(selected)-set(hist)),selected_removed=sorted(set(hist)-set(selected)),selected_changed=sorted((p,hist[p],v) for p,v in selected.items() if p in hist and hist[p]!=v),missing=missing,required=required,external=external)
root=graph('root');xold=graph('x',True);x=graph('x')
R=summary(root,'root');O=summary(xold,'x');X=summary(x,'x')
native={tuple(map(pair,l.split())) for l in (q/'logs/V03-root-graph.log').read_text().splitlines()}
def basic(s):return {k:v for k,v in s.items() if k not in ('missing','required','external')}

```

复现时仅运行只读研究代码；脚本直接以项目固定目录为输入，不生成文件。以排序 (源 path/version, 目标 path/version) 的边集合文本，每边 name(src)+空格+name(dst)+LF，main无 @version。根1144边 SHA-256 7462ef17bc12db850299e58f77e95655bc57098b815b48112a2c5802ffccc155；A-F02 x947边 642f67411304f2d8279fe72489e154f4391cfd0461aeb6fafb0ab0f6ad628977；A-F03 x952边 8af69c22a04ee185976c5fffa71700d3ca52bed8521456ba7ea2119523a7ff70。
