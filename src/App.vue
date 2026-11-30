<!--
  elips — Editor de LIcitacions PúbliqueS
  Copyright (C) 2026  Francesc Rambla i Marigot

  This program is free software: you can redistribute it and/or modify
  it under the terms of the GNU General Public License as published by
  the Free Software Foundation, either version 3 of the License, or
  (at your option) any later version.

  This program is distributed in the hope that it will be useful,
  but WITHOUT ANY WARRANTY; without even the implied warranty of
  MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
  GNU General Public License for more details.

  You should have received a copy of the GNU General Public License
  along with this program.  If not, see <https://www.gnu.org/licenses/>.
-->

<script setup>
import { ref, computed, onMounted, watch } from 'vue';
import { useWorkspaceStore } from './stores/workspace';
import { useWasmEngines } from './composables/useWasmEngines';
import { saveBinaryFile, getBinaryFile, deleteBinaryFile, deleteDbItem } from './utils/db';

import { useVersionHistory } from './composables/useVersionHistory';
import { useCollabFolder } from './composables/useCollabFolder';
import { useCollabSync } from './composables/useCollabSync';
import { useCollabRealtime, generateSessionCredentials, normalizeSignalingServers } from './composables/useCollabRealtime';
import { getDisplayNameOrFallback, setDisplayName as setCollabDisplayName, getUserColor } from './composables/useCollabIdentity';
import { useCloudAuth } from './composables/useCloudAuth';
import { useCloudSync } from './composables/useCloudSync';
import { syncWholeWorkspace, backfillWorkspaceCloudIndex } from './composables/useWorkspaceCloudBackup';
import { readLocalProjectSnapshot, writeLocalProjectSnapshot, classifyConflictMergeability } from './utils/projectSnapshot';
import { dedupeProjectName } from './utils/projectNaming';

// Components
import FileCard from './components/FileCard.vue';
import DataInspector from './components/DataInspector.vue';
import TemplateEditor from './components/TemplateEditor.vue';
import DocumentPreview from './components/DocumentPreview.vue';
import TerminalLog from './components/TerminalLog.vue';
import SettingsModal from './components/SettingsModal.vue';
import ExcelImportModal from './components/ExcelImportModal.vue';
import VersionHistoryModal from './components/VersionHistoryModal.vue';
import CollabPanel from './components/CollabPanel.vue';

const store = useWorkspaceStore();
const { initEngines, parseExcel, renderMarkdown, compileDocx, saveExcelData, saveExcelHierarchy, writeVirtualExcel, isLoading, stripHierarchyRefKeys } = useWasmEngines();

const {
  historyData,
  isHistoryModalOpen,
  loadHistory,
  resetHistoryState,
  reconstructStateForEntry,
  createSnapshot,
  recordChangeDiff,
  triggerDebouncedRecord,
  pauseAutoRecording,
  resumeAutoRecording,
  restoreVersion,
  startHourlyCheckInterval
} = useVersionHistory();

const isSettingsOpen = ref(false);
const isThemeDark = ref(localStorage.getItem('theme') === 'dark');
const isTerminalOpen = ref(false);

const isSidebarAutoHidden = ref(localStorage.getItem('sidebarAutoHidden') === 'true');
const isSidebarHovered = ref(false);

// Alterna el mode auto-amagat del tauler de control lateral i persisteix la preferència de l'usuari
const toggleSidebarAutoHide = () => {
  isSidebarAutoHidden.value = !isSidebarAutoHidden.value;
  localStorage.setItem('sidebarAutoHidden', String(isSidebarAutoHidden.value));
  store.addLog(
    isSidebarAutoHidden.value 
      ? "Tauler de control configurat en mode Auto-amagat (situa el cursor a l'esquerra per obrir-lo)." 
      : "Tauler de control fixat a la vista.", 
    "info"
  );
};

const buildCode = ref(typeof __BUILD_CODE__ !== 'undefined' ? __BUILD_CODE__ : 'BUILD-DEV');

// Set light/dark theme classes and data-theme attribute
if (isThemeDark.value) {
  document.body.classList.add('dark-theme');
  document.body.setAttribute('data-theme', 'dark');
  document.documentElement.setAttribute('data-theme', 'dark');
}

// Commuta entre tema clar i fosc, aplicant les classes/atributs al DOM i desant la preferència
const toggleTheme = () => {
  isThemeDark.value = !isThemeDark.value;
  if (isThemeDark.value) {
    document.body.classList.add('dark-theme');
    document.body.setAttribute('data-theme', 'dark');
    document.documentElement.setAttribute('data-theme', 'dark');
    localStorage.setItem('theme', 'dark');
  } else {
    document.body.classList.remove('dark-theme');
    document.body.removeAttribute('data-theme');
    document.documentElement.removeAttribute('data-theme');
    localStorage.setItem('theme', 'light');
  }
};

// Projects and Documents Management State
const currentProjectName = ref(localStorage.getItem('currentProjectName') || 'Default');
const savedProjectsList = ref(JSON.parse(localStorage.getItem('savedProjectsList') || '["Default"]'));
const isProjectsModalOpen = ref(false);

const activeDocName = ref(localStorage.getItem(`${currentProjectName.value}:activeDocName`) || 'Document Principal');
const documentsList = ref(JSON.parse(localStorage.getItem(`${currentProjectName.value}:documentsList`) || '["Document Principal"]'));

// Folder-based collaboration (Fase 1: connexió/desconnexió de carpeta i
// "carrega des de carpeta"; Fase 2: captura d'edicions locals al propi
// fitxer de deltes -- veure .claude/plans/unified-nibbling-adleman.md).
const isCollabPanelOpen = ref(false);
const collabDisplayName = ref(getDisplayNameOrFallback());
const collabFolder = useCollabFolder(currentProjectName);
const {
  isCollabSupported,
  folderStatus: collabFolderStatus,
  folderName: collabFolderName,
  connectFolder: connectCollabFolder,
  loadProjectFromFolder: loadProjectFromCollabFolder,
  reconnectFolder: reconnectCollabFolder,
  requestPermission: requestCollabPermission,
  disconnectFolder: disconnectCollabFolder,
} = collabFolder;

const {
  startCollabSync,
  stopCollabSync,
  connectedPeers: collabConnectedPeers,
  collabActivityLog,
} = useCollabSync(collabFolder, () => buildProjectZipBlob());
watch(collabFolderStatus, (status) => {
  if (status === 'connected') {
    startCollabSync();
  } else {
    stopCollabSync();
  }
});

// Sessió en viu WebRTC+Yjs (Fase 10/11 -- veure .claude/plans/
// unified-nibbling-adleman.md): alternativa complementària a la carpeta
// compartida, no un reemplaçament -- totes dues poden estar connectades
// alhora al mateix projecte. Exposada a window per a depuració/verificació,
// mateix criteri que window.store a main.js.
// buildProjectZipBlob/importProjectZip s'injecten com a llambdes (no per
// referència directa) perquè es defineixen més avall en aquest mateix
// script setup -- cridar useCollabRealtime(buildProjectZipBlob, ...) aquí
// mateix els avaluaria com a identificadors abans que el seu `const`
// s'hagi inicialitzat (temporal dead zone). Dins d'una llambda, no
// s'avaluen fins que es criden de debò, ja amb l'script sencer executat --
// mateix idioma que `useCollabSync(collabFolder, () => buildProjectZipBlob())`
// ja fa servir uns quants punts més avall.
const collabRealtime = useCollabRealtime(() => buildProjectZipBlob(), (file) => importProjectZip(file));
const {
  sessionStatus: collabRealtimeStatus,
  lastRealtimeError: collabRealtimeError,
  currentRoomId: collabRealtimeRoomId,
  currentPassword: collabRealtimePassword,
  currentDocName: collabRealtimeDocName,
  currentSignalingServer: collabRealtimeSignalingServer,
  pendingProjectName: collabRealtimePendingProjectName,
  transferProgress: collabRealtimeTransferProgress,
  connectedPeers: collabRealtimePeers,
  startRealtimeSession,
  switchRealtimeDocument,
  stopRealtimeSession,
  closeRealtimeForProject,
  resumeOfflineCapture,
  requestAndImportProject,
  setLocalCursor,
  setLocalEditingPath,
  bindCellText,
  setLocalCellCursor,
} = collabRealtime;
window.collabRealtime = collabRealtime;

// Sincronització al núvol (Fase 24 -- veure .claude/plans/
// unified-nibbling-adleman.md): tercer transport, independent dels altres
// dos. Per ara només autenticació; la persistència/sincronització real de
// projectes arriba a les Fases 25-27. Exposada a window per depuració,
// mateix criteri que collabRealtime.
const cloudAuth = useCloudAuth();
const {
  authStatus: cloudAuthStatus,
  currentUser: cloudCurrentUser,
  lastAuthError: cloudAuthError,
  signIn: signInCloud,
  signOut: signOutCloud,
} = cloudAuth;
window.cloudAuth = cloudAuth;

const handleCloudSignIn = async ({ email, password }) => {
  try {
    await signInCloud(email, password);
    await refreshMyCloudProjects();
  } catch (e) {
    // cloudAuthError ja es mostra a CollabPanel.vue -- cap alert() addicional.
  }
};
const handleCloudSignOut = async () => {
  try {
    await signOutCloud();
  } catch (e) {
    store.addLog(`Error en tancar la sessió del núvol: ${e.message}`, 'error');
  }
};

// Fase 25 (veure el pla): motor real de sincronització al núvol -- cada
// projecte LOCAL pot vincular-se a UN projecte al núvol (document d'accés
// + canal de dades), mai més d'un alhora.
//
// Fase 28: adaptador del fitxer Excel d'origen, injectat perquè
// useCloudSync.js no hagi de tocar mai IndexedDB/`localStorage` directament
// (seguint el mateix criteri que els canals JSON, que només toquen
// `store.*`) -- aquest mòdul és qui té `saveBinaryFile`/`currentProjectName`
// a mà. `setFile` reemplaça NOMÉS el fitxer baixable (IndexedDB + store.excelFile/
// Name/Size + localStorage), EXPRÉSSAMENT sense tornar a analitzar-lo amb
// el motor WASM ni tocar `store.excelJsonData`/`editorMetadata` -- aquests
// ja tenen el seu propi canal sincronitzat (`data`/`schema`), i reprocessar
// l'Excel rebut els sobreescriuria amb el contingut ESTÀTIC del fitxer en
// lloc de l'estat ja fusionat/evolucionat.
const excelFileCloudAdapter = {
  getBuffer: async () => (store.excelFile ? await store.excelFile.arrayBuffer() : null),
  getFileName: () => store.excelFileName,
  setFile: async (buffer, fileName) => {
    const pName = currentProjectName.value;
    await saveBinaryFile(`${pName}:excelFileBuffer`, buffer);
    store.excelFileName = fileName;
    store.excelFileSize = buffer.byteLength;
    localStorage.setItem(`${pName}:excelFileName`, fileName);
    localStorage.setItem(`${pName}:excelFileSize`, String(buffer.byteLength));
    store.excelFile = new File([buffer], fileName, { type: 'application/vnd.openxmlformats-officedocument.spreadsheetml.sheet' });
  },
};
// Fase 28.3: mateix idioma que excelFileCloudAdapter, per al document de
// referència .docx del document ACTIU (el canal `refDoc:<docName>` només
// és vinculat mentre aquell docName ho és, mateix invariant que el canal
// `template`). `getBuffer` llegeix IndexedDB DIRECTAMENT (no
// `store.refDocFile.arrayBuffer()`): `loadDocumentConfig` (App.vue)
// restaura `store.refDocFile` de manera ASÍNCRONA i sense esperar-la (un
// `.then()` sense `await`) en canviar de document -- si `getBuffer`
// llegís `store.refDocFile`, sembrar el canal just en commutar hi podria
// trobar-lo encara a `null` i sembrar-lo buit per error, encara que el
// document SÍ tingui un fitxer de referència (ja persistit a IndexedDB,
// només pendent de reflectir-se a l'store). Llegir la font real evita
// aquesta carrera per construcció.
const refDocCloudAdapter = {
  getBuffer: async () => {
    const pName = currentProjectName.value;
    const dName = activeDocName.value;
    return await getBinaryFile(`${pName}:doc:${dName}:refDocBuffer`);
  },
  getFileName: () => store.refDocFileName,
  setFile: async (buffer, fileName) => {
    const pName = currentProjectName.value;
    const dName = activeDocName.value;
    await saveBinaryFile(`${pName}:doc:${dName}:refDocBuffer`, buffer);
    store.refDocFileName = fileName;
    store.refDocFileSize = buffer.byteLength;
    localStorage.setItem(`${pName}:doc:${dName}:refDocFileName`, fileName);
    localStorage.setItem(`${pName}:doc:${dName}:refDocFileSize`, String(buffer.byteLength));
    store.refDocFile = new File([buffer], fileName, { type: 'application/vnd.openxmlformats-officedocument.wordprocessingml.document' });
  },
};
// Fase 28.2: `documentsList` és un `ref` propi d'App.vue (no un camp de
// l'store de Pinia), per això cal injectar-lo igual que els adaptadors
// binaris. `setLocal` sembra PRIMER les claus per defecte de
// `localStorage` de qualsevol document nou-arribat -- mateixa seqüència
// exacta que createNewDocument ja fa en crear-ne un de nou -- ABANS
// d'actualitzar `documentsList.value`, perquè un document "aparegut"
// remotament sigui immediatament usable en commutar-s'hi (no trenqui per
// claus inexistents).
const documentsListCloudAdapter = {
  getLocal: () => documentsList.value,
  setLocal: (remoteList) => {
    const pName = currentProjectName.value;
    const newNames = remoteList.filter((n) => !documentsList.value.includes(n));
    newNames.forEach((cleanName) => {
      localStorage.setItem(`${pName}:doc:${cleanName}:templateText`, '');
      localStorage.setItem(`${pName}:doc:${cleanName}:templateFileName`, '');
      localStorage.setItem(`${pName}:doc:${cleanName}:templateFileSize`, '0');
      localStorage.setItem(`${pName}:doc:${cleanName}:refDocFileName`, '');
      localStorage.setItem(`${pName}:doc:${cleanName}:refDocFileSize`, '0');
      const defaultFileBase = cleanName.toLowerCase().replace(/\s+/g, '_');
      localStorage.setItem(`${pName}:doc:${cleanName}:outNameDocx`, `${defaultFileBase}.docx`);
      localStorage.setItem(`${pName}:doc:${cleanName}:outNameMd`, `${defaultFileBase}.md`);
    });
    documentsList.value = remoteList;
    localStorage.setItem(`${pName}:documentsList`, JSON.stringify(remoteList));
  },
};
// Fase 29 (reforç): a diferència de refDocCloudAdapter/excelFileCloudAdapter
// (sempre sobre el document/fitxer ACTIU), aquest adaptador llegeix el
// contingut d'un document QUALSEVOL per nom -- usat NOMÉS per
// useCloudSync.js en activar la sincronització per primer cop, per sembrar
// per endavant el canal template/refDoc de TOTS els documents del
// projecte (no només l'actiu en aquell instant). Sense això, un altre
// membre que s'uneixi més tard i tingui, per coincidència de nom (típicament
// "Document Principal", el nom per defecte de qualsevol projecte), aquell
// mateix document com a actiu localment podria arribar a ser qui sembra
// per primer cop aquell canal -- amb el SEU propi contingut local, no
// relacionat -- esborrant en aparença el contingut legítim del propietari
// en commutar-hi (bug real reportat per l'usuari).
const multiDocCloudAdapter = {
  getTemplateText: (dName) => localStorage.getItem(`${currentProjectName.value}:doc:${dName}:templateText`) || '',
  getRefDocBuffer: (dName) => getBinaryFile(`${currentProjectName.value}:doc:${dName}:refDocBuffer`),
  getRefDocFileName: (dName) => localStorage.getItem(`${currentProjectName.value}:doc:${dName}:refDocFileName`) || '',
};
const cloudSync = useCloudSync(cloudAuth, undefined, {
  excelFile: excelFileCloudAdapter,
  refDoc: refDocCloudAdapter,
  documentsList: documentsListCloudAdapter,
  multiDoc: multiDocCloudAdapter,
});
const {
  cloudSyncStatus,
  cloudProjectId,
  lastCloudSyncError,
  cloudActivityLog,
  isApplyingInitialSync: isCloudApplyingInitialSync,
  projectAccess: cloudProjectAccess,
  isCurrentUserOwner: isCloudProjectOwner,
  activateCloudSync,
  getCloudProjectInfo,
  joinCloudProject,
  deactivateCloudSync,
  addProjectMember: addCloudProjectMember,
  removeProjectMember: removeCloudProjectMember,
  renameCloudProject,
  listMyCloudProjects,
  backfillUserProjectIndex,
  seedCloudProjectFromSnapshot,
  overwriteCloudProjectContent,
  fetchCloudProjectSnapshotOnce,
  bindCloudTemplateDocument,
  captureExcelFileIfChanged,
  bindCloudRefDocDocument,
  captureRefDocIfChanged,
} = cloudSync;
window.cloudSync = cloudSync;

const handleActivateCloudSync = async () => {
  try {
    await activateCloudSync(currentProjectName.value, activeDocName.value);
    bumpCloudLinkVersion();
  } catch (e) {
    alert(`Error en activar la sincronització al núvol: ${e.message}`);
  }
};
// Fase 31 (veure el pla): unir-se a un projecte al núvol SEMPRE crea un
// projecte LOCAL nou (amb el nom real del projecte, desduplicat), mai
// sobreescriu el que ja tinguis obert -- per això ja no cal cap confirm()
// d'avís de sobreescriptura. `getCloudProjectInfo` (abans part de
// `joinCloudProject`) cal cridar-lo ABANS de decidir el nom local nou.
const handleJoinCloudProject = async (id) => {
  try {
    const info = await getCloudProjectInfo(id);
    await joinCloudProjectAsNewLocalProject(info.projectId, info.projectName);
  } catch (e) {
    alert(`Error en unir-te al projecte al núvol: ${e.message}`);
  }
};
const handleOpenCloudProjectFromListing = async (projectId, projectName) => {
  try {
    await joinCloudProjectAsNewLocalProject(projectId, projectName);
  } catch (e) {
    alert(`Error en obrir el projecte al núvol: ${e.message}`);
  }
};
// Desconnexió manual (botó de CollabPanel.vue) -- a diferència de canviar
// de projecte (deactivateCloudSync(), que ara MAI oblida la credencial,
// Fase 27), aquí sí cal OBLIDAR-LA de debò: si no, tornar a obrir el mateix
// projecte el reconnectaria en contra de la voluntat explícita de l'usuari
// -- mateix criteri que handleStopRealtimeSession (Fase 15).
const handleDeactivateCloudSync = async () => {
  await deactivateCloudSync();
  localStorage.removeItem(`${currentProjectName.value}:cloudProjectId`);
  bumpCloudLinkVersion();
};
const handleAddCloudProjectMember = async (email) => {
  try {
    await addCloudProjectMember(email);
  } catch (e) {
    alert(`Error en afegir el membre: ${e.message}`);
  }
};
const handleRemoveCloudProjectMember = async (email) => {
  try {
    await removeCloudProjectMember(email);
  } catch (e) {
    alert(`Error en treure el membre: ${e.message}`);
  }
};
const handleRenameCloudProject = async (newName) => {
  try {
    await renameCloudProject(newName);
  } catch (e) {
    alert(`Error en canviar el nom del projecte al núvol: ${e.message}`);
  }
};

// Fase 31: llistat "Projectes als quals tens accés" a CollabPanel.vue --
// a diferència de `cloudProjectAccess` (que és d'AQUEST projecte local, via
// `onSnapshot`), aquest és un llistat d'ABAST DE COMPTE (quins projectes al
// núvol, sencers, té accés aquest correu), llegit amb `getDocs` d'un sol
// cop (no cal `onSnapshot` -- canvia només quan algú t'afegeix/treu, cosa
// que ja es reflecteix en refer la llista la pròxima vegada que s'obri el
// panell). Refet en obrir el panell (si ja hi ha sessió) i just després
// d'iniciar sessió.
const myCloudProjects = ref([]);
const refreshMyCloudProjects = async () => {
  if (!cloudCurrentUser.value) { myCloudProjects.value = []; return; }
  try {
    myCloudProjects.value = await listMyCloudProjects();
  } catch (e) {
    store.addLog(`Error en llistar els projectes al núvol: ${e.message}`, 'warning');
  }
};
watch(isCollabPanelOpen, (open) => { if (open) refreshMyCloudProjects(); });

// Fase 35 (veure el pla, "Fases 34-37: de 'compartir un projecte' a 'còpia
// de seguretat de tot l'espai de treball al núvol'"): en lloc de requerir
// un clic d'"Activa" per cada projecte, en connectar-se al núvol es
// comprova TOT `savedProjectsList` -- qualsevol projecte encara no
// vinculat es crea automàticament al núvol (còpia de seguretat silenciosa)
// si el seu nom és lliure, o es registra com a conflicte pendent (Fase 36)
// si ja hi ha un projecte al núvol amb aquest mateix nom. `pendingCloudConflicts`
// és llegit/consumit per `CollabPanel.vue` (Fase 36).
const pendingCloudConflicts = ref([]);
window.pendingCloudConflicts = pendingCloudConflicts;

// Fase 38 (visibilitat): localStorage no és reactiu per si sol -- aquest
// comptador es fa servir NOMÉS perquè `workspaceCloudStatus` sàpiga quan
// cal rellegir-lo. Qualsevol punt que vincula/desvincula un projecte local
// d'un identificador de núvol (escombrat automàtic, activar/desactivar,
// unir-se, resoldre un conflicte) crida `bumpCloudLinkVersion()`.
const cloudLinkVersion = ref(0);
const bumpCloudLinkVersion = () => { cloudLinkVersion.value++; };
const isProjectCloudLinked = (name) => {
  void cloudLinkVersion.value;
  return !!localStorage.getItem(`${name}:cloudProjectId`);
};
// Estat de sincronització de TOT l'espai de treball local, consumit per
// `CollabPanel.vue` (visibilitat -- quins projectes ja estan sincronitzats,
// quins no, i quins tenen un conflicte de nom pendent) i pel llistat de
// "Gestió de Projectes" (icona núvol / check verd per projecte).
const workspaceCloudStatus = computed(() => savedProjectsList.value.map((name) => ({
  name,
  isCurrent: name === currentProjectName.value,
  linked: isProjectCloudLinked(name),
  hasPendingConflict: pendingCloudConflicts.value.some((c) => c.localName === name),
})));
const syncWholeWorkspaceWithCloud = async () => {
  if (!cloudCurrentUser.value) return;
  try {
    await syncWholeWorkspace({
      savedProjectNames: savedProjectsList.value,
      isLinked: (name) => !!localStorage.getItem(`${name}:cloudProjectId`),
      linkProject: (name, id) => { localStorage.setItem(`${name}:cloudProjectId`, id); bumpCloudLinkVersion(); },
      listMyCloudProjects,
      readLocalProjectSnapshot,
      seedCloudProjectFromSnapshot,
      logEvent: (text, type) => store.addLog(text, type),
      onConflict: (conflict) => {
        if (!pendingCloudConflicts.value.some((c) => c.localName === conflict.localName)) {
          pendingCloudConflicts.value.push(conflict);
          store.addLog(`El projecte '${conflict.localName}' coincideix de nom amb un projecte ja existent al núvol -- cal decidir què fer-ne (obre el panell de col·laboració).`, 'warning');
        }
      },
    });
  } catch (e) {
    store.addLog(`Error en sincronitzar l'espai de treball amb el núvol: ${e.message}`, 'warning');
  }
  // Fase 39 (reforç, vegeu el pla): `backfillUserProjectIndex` (Fase 30)
  // només es reparava per al projecte ACTIU en reconnectar -- qualsevol
  // altre projecte ja vinculat però "adormit" (mai ha estat l'actiu en cap
  // sessió des que l'índex existeix) quedava invisible per sempre a
  // "Projectes als quals tens accés", encara que sincronitzés
  // perfectament en segon pla -- la causa real d'un cas reportat on
  // l'espai de treball mostrava més projectes "sincronitzats" que no pas
  // "als quals tens accés". Es repara aquí per a TOT `savedProjectsList`,
  // no només per al projecte actiu.
  try {
    await backfillWorkspaceCloudIndex({
      savedProjectNames: savedProjectsList.value,
      getLinkedId: (name) => localStorage.getItem(`${name}:cloudProjectId`),
      backfillUserProjectIndex,
      email: cloudCurrentUser.value.email,
    });
    await refreshMyCloudProjects();
  } catch (e) {
    store.addLog(`Error en reparar l'índex de projectes al núvol: ${e.message}`, 'warning');
  }
  // Si el projecte ACTIU acaba de quedar vinculat per l'escombrat de dalt
  // (cas sense xoc -- la còpia de seguretat l'ha creat i enllaçat ara
  // mateix), `seedCloudProjectFromSnapshot` només hi escriu una instantània
  // d'un sol cop -- mai vincula el motor de canals en viu (`onSnapshot`,
  // `cloudSyncStatus`) perquè no sap que es tracta precisament del projecte
  // que s'està editant ara mateix. Sense aquesta crida, les edicions
  // d'aquesta mateixa sessió no es sincronitzarien fins a la pròxima
  // recàrrega de la pàgina -- `tryAutoReconnectCloudSync` ja és idempotent
  // (no fa res si ja està connectant/connectat o si encara no hi ha enllaç,
  // p. ex. perquè ha quedat pendent d'un conflicte).
  await tryAutoReconnectCloudSync(currentProjectName.value);
};

// Fase 27 (vegeu el pla): reconnexió transparent a la sincronització al
// núvol prèvia d'aquest projecte en reobrir-lo -- mateix criteri que
// tryAutoReconnectRealtime (Fase 15): sense cap botó ni confirmació, i cap
// `alert()` en cas d'error (només un registre informatiu). `activateCloudSync`
// ja és idempotent per a un identificador existent (bindToProject amb
// seed:false), així que reutilitzar-la aquí tal qual no en duplica res.
// A diferència de la sessió en viu, aquí cal que la sessió de Firebase
// (cloudAuth, asíncrona -- `onAuthStateChanged`, useCloudAuth.js) ja s'hagi
// restaurat abans de poder vincular res; com que pot arribar abans o
// després que el projecte ja estigui carregat, aquesta mateixa funció es
// crida també des del watcher de `cloudCurrentUser` de més avall, per
// cobrir l'ordre invers (el cas habitual en recarregar la pàgina: el
// projecte es restaura abans que `onAuthStateChanged` respongui).
const tryAutoReconnectCloudSync = async (name) => {
  if (!localStorage.getItem(`${name}:cloudProjectId`)) return;
  if (!cloudCurrentUser.value) return; // el watcher de cloudCurrentUser ho reintentarà
  if (cloudSyncStatus.value === 'connecting' || cloudSyncStatus.value === 'connected') return;
  try {
    await activateCloudSync(name, activeDocName.value);
  } catch (e) {
    store.addLog(`No s'ha pogut reconnectar automàticament a la sincronització al núvol: ${e.message}`, 'info');
  }
};

// Fase 36 (veure el pla): resolució dels conflictes que l'escombrat de la
// Fase 35 deixa pendents -- les quatre opcions que l'usuari ha demanat.
// Totes quatre acaben traient l'entrada de `pendingCloudConflicts` i
// desant `${localName}:cloudProjectId`, EXCEPTE "fusiona" quan la fusió no
// és possible (es queda pendent, amb un avís del motiu).
const removeCloudConflict = (localName) => {
  pendingCloudConflicts.value = pendingCloudConflicts.value.filter((c) => c.localName !== localName);
};

// (a) Crea un projecte NOU al núvol amb un nom diferent (desduplicat) --
// el nom LOCAL no canvia, només el que es desa a `_access/doc` d'aquest
// altre projecte (mateixa asimetria ja acceptada des de la Fase 31).
const resolveCloudConflictCreateNew = async (conflict) => {
  const localSnapshot = await readLocalProjectSnapshot(conflict.localName);
  const existingCloudNames = (await listMyCloudProjects()).map((p) => p.projectName);
  const newCloudName = dedupeProjectName(conflict.localName, existingCloudNames);
  const id = crypto.randomUUID();
  await seedCloudProjectFromSnapshot(id, newCloudName, localSnapshot);
  localStorage.setItem(`${conflict.localName}:cloudProjectId`, id);
  bumpCloudLinkVersion();
  removeCloudConflict(conflict.localName);
  if (conflict.localName === currentProjectName.value) await tryAutoReconnectCloudSync(conflict.localName);
  store.addLog(`S'ha creat un projecte nou al núvol ("${newCloudName}") per al projecte local '${conflict.localName}'.`, 'success');
};

// (b) Sobreescriu el projecte JA EXISTENT al núvol amb el contingut local.
const resolveCloudConflictOverwriteCloud = async (conflict) => {
  const localSnapshot = await readLocalProjectSnapshot(conflict.localName);
  await overwriteCloudProjectContent(conflict.cloudProjectId, localSnapshot);
  localStorage.setItem(`${conflict.localName}:cloudProjectId`, conflict.cloudProjectId);
  bumpCloudLinkVersion();
  removeCloudConflict(conflict.localName);
  if (conflict.localName === currentProjectName.value) await tryAutoReconnectCloudSync(conflict.localName);
  store.addLog(`El projecte al núvol s'ha sobreescrit amb el contingut local de '${conflict.localName}'.`, 'success');
};

// (c) Sobreescriu el projecte LOCAL amb el contingut del núvol -- si és
// l'ACTIU, mai s'escriu `localStorage` directament (quedaria desactualitzat
// respecte a `store.*`): en lloc d'això, es desa l'enllaç i es reutilitza
// `activateCloudSync` (branca de reconnexió, `seed:false`), que ja sap
// aplicar el contingut remot a `store.*` en viu pel mateix mecanisme de
// sempre.
const resolveCloudConflictOverwriteLocal = async (conflict) => {
  if (conflict.localName === currentProjectName.value) {
    localStorage.setItem(`${conflict.localName}:cloudProjectId`, conflict.cloudProjectId);
    bumpCloudLinkVersion();
    removeCloudConflict(conflict.localName);
    await activateCloudSync(conflict.localName, activeDocName.value);
  } else {
    const cloudSnapshot = await fetchCloudProjectSnapshotOnce(conflict.cloudProjectId);
    await writeLocalProjectSnapshot(conflict.localName, cloudSnapshot);
    localStorage.setItem(`${conflict.localName}:cloudProjectId`, conflict.cloudProjectId);
    bumpCloudLinkVersion();
    removeCloudConflict(conflict.localName);
  }
  store.addLog(`El projecte local '${conflict.localName}' s'ha sobreescrit amb el contingut del núvol.`, 'success');
};

// (d) Intenta fusionar-los -- només quan les dades centrals coincideixen
// EXACTAMENT a totes dues bandes (vegeu `classifyConflictMergeability`,
// límit honest documentat allà). Si no és possible, es queda pendent amb
// un avís del motiu -- mai s'aplica una fusió parcial en silenci.
const resolveCloudConflictMerge = async (conflict) => {
  const [localSnapshot, cloudSnapshot] = await Promise.all([
    readLocalProjectSnapshot(conflict.localName),
    fetchCloudProjectSnapshotOnce(conflict.cloudProjectId),
  ]);
  const result = classifyConflictMergeability(localSnapshot, cloudSnapshot);
  if (!result.mergeable) {
    store.addLog(`No s'ha pogut fusionar '${conflict.localName}' automàticament: ${result.reason} Tria una altra opció.`, 'warning');
    return;
  }
  await overwriteCloudProjectContent(conflict.cloudProjectId, result.mergedSnapshot);
  localStorage.setItem(`${conflict.localName}:cloudProjectId`, conflict.cloudProjectId);
  bumpCloudLinkVersion();
  removeCloudConflict(conflict.localName);
  if (conflict.localName === currentProjectName.value) await activateCloudSync(conflict.localName, activeDocName.value);
  store.addLog(`El projecte '${conflict.localName}' s'ha fusionat correctament amb el del núvol.`, 'success');
};

const handleResolveCloudConflict = async ({ localName, option }) => {
  const conflict = pendingCloudConflicts.value.find((c) => c.localName === localName);
  if (!conflict) return;
  try {
    if (option === 'create-new') await resolveCloudConflictCreateNew(conflict);
    else if (option === 'overwrite-cloud') await resolveCloudConflictOverwriteCloud(conflict);
    else if (option === 'overwrite-local') await resolveCloudConflictOverwriteLocal(conflict);
    else if (option === 'merge') await resolveCloudConflictMerge(conflict);
  } catch (e) {
    store.addLog(`Error en resoldre el conflicte de '${localName}': ${e.message}`, 'error');
  }
};
window.handleResolveCloudConflict = handleResolveCloudConflict;

// Reintent en resoldre's la sessió de Firebase DESPRÉS que el projecte ja
// estigui carregat (vegeu més amunt) -- només per al projecte ACTUALMENT
// obert; si l'usuari ja n'ha canviat quan arriba, `currentProjectName.value`
// ja apunta al nou, que és exactament el que cal comprovar.
watch(cloudCurrentUser, (user) => {
  if (user) {
    tryAutoReconnectCloudSync(currentProjectName.value);
    // Si el tauler ja estava obert ABANS que `onAuthStateChanged` es
    // resolgués (el cas habitual en recarregar la pàgina amb una sessió
    // de Firebase ja persistida), `watch(isCollabPanelOpen, ...)` no es
    // torna a disparar perquè `isCollabPanelOpen` no canvia -- sense
    // això, `myCloudProjects` es queda buit per sempre i el tauler només
    // mostra el camp d'enganxar un identificador.
    if (isCollabPanelOpen.value) refreshMyCloudProjects();
    syncWholeWorkspaceWithCloud();
  }
});

// Desat per poder tornar a intentar la connexió, amb les mateixes
// credencials, un cop `handleRequestProjectTransfer` hagi importat el
// projecte que faltava (Fase 14) -- startRealtimeSession() ja no les
// conserva en aquell cas, perquè no arriba a l'estat 'connected'.
const lastRealtimeJoinAttempt = ref(null);

// Fase 18 (vegeu el pla): quan el codi de sessió porta incrustat el
// servidor de senyalització que s'hi ha fet servir, es prova primer (camí
// ràpid -- normalment l'únic pas) i, si falla, es cau EN SILENCI (sense
// `confirm()`, a diferència del mecanisme de preferit de la Fase 11.3: aquí
// és un valor d'un sol ús, no una preferència persistent de l'usuari) a la
// pròpia llista configurada. Sense `preferredUrl`, retorna `undefined`
// perquè `startRealtimeSession` faci servir el seu propi valor per defecte
// (`store.config.collabSignalingServers`) sense cap canvi de comportament.
const signalingListWithPreferred = (preferredUrl) => {
  if (!preferredUrl) return undefined;
  const ownUrls = normalizeSignalingServers(store.config.collabSignalingServers).map((s) => s.url);
  return [preferredUrl, ...ownUrls.filter((u) => u !== preferredUrl)];
};

const handleStartRealtimeSession = async () => {
  try {
    const { roomId, password } = generateSessionCredentials();
    await startRealtimeSession({
      roomId,
      password,
      mode: 'start',
      projectName: currentProjectName.value,
      docName: activeDocName.value,
    });
  } catch (e) {
    alert(`Error en iniciar la sessió en viu: ${e.message}`);
  }
};

const handleJoinRealtimeSession = async ({ roomId, password, signaling }) => {
  lastRealtimeJoinAttempt.value = { roomId, password, signaling };
  try {
    await startRealtimeSession({
      roomId,
      password,
      signaling: signalingListWithPreferred(signaling),
      mode: 'join',
      projectName: currentProjectName.value,
      savedProjectNames: savedProjectsList.value,
      docName: activeDocName.value,
    });
  } catch (e) {
    alert(`Error en unir-se a la sessió en viu: ${e.message}`);
  }
};

const handleRequestProjectTransfer = async () => {
  try {
    await requestAndImportProject();
    // El projecte ja coincideix localment -- torna a connectar amb les
    // mateixes credencials, ara amb les dades acabades d'actualitzar.
    if (lastRealtimeJoinAttempt.value) {
      await startRealtimeSession({
        roomId: lastRealtimeJoinAttempt.value.roomId,
        password: lastRealtimeJoinAttempt.value.password,
        signaling: signalingListWithPreferred(lastRealtimeJoinAttempt.value.signaling),
        mode: 'join',
        projectName: currentProjectName.value,
        savedProjectNames: savedProjectsList.value,
        docName: activeDocName.value,
      });
    }
  } catch (e) {
    alert(`Error en sol·licitar el projecte: ${e.message}`);
  }
};

// Fase 15 (vegeu el pla): en connectar amb èxit (iniciar, unir-se, o la
// reconnexió automàtica de més avall), desa `{roomId, password}` per a
// AQUEST projecte -- mateix patró de clau que la resta de dades per
// projecte (`${name}:excelJsonData`). Un únic watcher cobreix els tres
// camins (start/join/reconnexió automàtica) sense tocar cada punt de crida.
watch(collabRealtimeStatus, (status) => {
  if (status === 'connected' && collabRealtimeRoomId.value && collabRealtimePassword.value) {
    localStorage.setItem(`${currentProjectName.value}:collabRealtimeSession`, JSON.stringify({
      roomId: collabRealtimeRoomId.value,
      password: collabRealtimePassword.value,
      // Fase 18: desa també quin servidor de senyalització ha funcionat --
      // la propera reconnexió automàtica el prova primer (camí ràpid),
      // sense haver de tornar a provar tota la llista configurada.
      signaling: collabRealtimeSignalingServer.value || undefined,
    }));
  }
});

// Reconnexió transparent a la sessió en viu prèvia d'un projecte en
// reobrir-lo (Fase 15) -- decisió explícita de l'usuari: sense cap botó ni
// confirmació. Les credencials vénen de la PRÒPIA localStorage (desades pel
// watcher de dalt en connectar), mai d'un codi passat a mà per algú, per
// això es fa servir mode:'start' -- salta l'espera/validació de nom de
// projecte de la Fase 11.1 (ja sabem que hi pertanyem) i és idempotent si
// la sala ja existeix. Els errors només es registren al log (mai `alert()`):
// que no hi hagi ningú connectat, o que el servidor de senyalització falli,
// no ha de ser una interrupció per a qui només ha obert un projecte.
const tryAutoReconnectRealtime = async (name) => {
  let saved = null;
  try {
    saved = JSON.parse(localStorage.getItem(`${name}:collabRealtimeSession`) || 'null');
  } catch (_) { /* ignore */ }
  if (!saved || !saved.roomId || !saved.password) return;
  try {
    await startRealtimeSession({
      roomId: saved.roomId,
      password: saved.password,
      signaling: signalingListWithPreferred(saved.signaling),
      mode: 'start',
      projectName: name,
      docName: activeDocName.value,
    });
  } catch (e) {
    store.addLog(`No s'ha pogut reconnectar automàticament a la sessió en viu: ${e.message}`, 'info');
  }
};

// Desconnexió manual (botó de CollabPanel.vue) -- a diferència de canviar
// de projecte, aquí cal OBLIDAR la credencial desada: si no, tornar a obrir
// el mateix projecte la reconnectaria en contra de la voluntat explícita de
// l'usuari.
const handleStopRealtimeSession = () => {
  stopRealtimeSession();
  localStorage.removeItem(`${currentProjectName.value}:collabRealtimeSession`);
};

// Fase 19: la icona de col·laboració de la barra d'eines reflecteix
// QUALSEVOL dels dos transports (carpeta compartida o sessió en viu) --
// abans només hi havia indicador per a la carpeta. S'il·lumina si algun
// dels dos està connectat, amb un rètol que diu quin(s) i, per a la sessió
// en viu, quanta gent més hi ha ara mateix.
const isCollabActive = computed(() => collabFolderStatus.value === 'connected' || collabRealtimeStatus.value === 'connected');
const collabActivityTitle = computed(() => {
  const parts = [];
  if (collabFolderStatus.value === 'connected') parts.push('carpeta compartida connectada');
  if (collabRealtimeStatus.value === 'connected') {
    const others = collabRealtimePeers.value.filter((p) => !p.isSelf).length;
    parts.push(others > 0
      ? `sessió en viu connectada (${others} participant${others === 1 ? '' : 's'} més)`
      : 'sessió en viu connectada (ningú més encara)');
  }
  return parts.length > 0
    ? `🔗 Col·laboració -- ${parts.join('; ')}`
    : '🔗 Col·laboració via carpeta compartida o sessió en viu';
});

// Fase 20: participants de la sessió en viu, filtrats al que
// TemplateEditor.vue necessita per renderitzar-hi cursors remots --
// exclou-me a mi mateix i qualsevol company que ara mateix sigui a un
// ALTRE document d'aquest mateix projecte (Fase 11.2).
const templateCollabPeers = computed(() => {
  if (collabRealtimeStatus.value !== 'connected') return [];
  return collabRealtimePeers.value.filter((p) => !p.isSelf && p.docName === activeDocName.value);
});

const handleUpdateTemplateCursor = (cursor) => {
  setLocalCursor(activeDocName.value, cursor);
};

// Fase 21: participants de la sessió en viu que tenen enfocat ara mateix
// algun camp del model de dades -- abast de PROJECTE (com els canals
// schema/data), no de document, per això no es filtra per activeDocName
// com templateCollabPeers.
const dataRemoteEditingPaths = computed(() => {
  if (collabRealtimeStatus.value !== 'connected') return [];
  return collabRealtimePeers.value
    .filter((p) => !p.isSelf && p.editingPath)
    .map((p) => ({ path: p.editingPath, displayName: p.displayName, color: getUserColor(p.userId) }));
});

const handleEditingPathChange = (path) => {
  setLocalEditingPath(path);
};

// Fase 23: participants sencers amb un cursor publicat dins l'editor
// visual d'UNA cel·la (abast de projecte, com dataRemoteEditingPaths) --
// NO es filtra pel camí aquí: DataInspector.vue/NestedDataNode.vue el
// filtren localment pel camí que tinguin obert ara mateix al seu propi
// modal, mateix criteri que remoteEditingPaths ja fa servir.
const remoteCellCursors = computed(() => {
  if (collabRealtimeStatus.value !== 'connected') return [];
  return collabRealtimePeers.value.filter((p) => !p.isSelf && p.cellCursor);
});

const handleConnectCollabFolder = async () => {
  try {
    await connectCollabFolder(buildProjectZipBlob);
  } catch (e) {
    alert(`Error en connectar la carpeta de col·laboració: ${e.message}`);
  }
};

const handleLoadProjectFromCollabFolder = async () => {
  try {
    const result = await loadProjectFromCollabFolder(importProjectZip);
    if (!result?.cancelled) {
      isProjectsModalOpen.value = false;
    }
  } catch (e) {
    alert(`Error en carregar el projecte des de la carpeta: ${e.message}`);
  }
};

const handleUpdateCollabDisplayName = (name) => {
  setCollabDisplayName(name);
  collabDisplayName.value = getDisplayNameOrFallback();
};

// Control Panel Internal Tabs ('downloads' | 'outline')
const controlPanelTab = ref('downloads');

const documentOutline = computed(() => {
  // Context A: Mode Plantilla (Plantilles / Template Editor)
  if (store.activeTab === 'template') {
    const rawText = store.templateText || '';
    if (!rawText) return [];
    
    const lines = rawText.split(/\r?\n/);
    const outline = [];
    let headingCount = 0;
    
    lines.forEach((line, index) => {
      const match = line.match(/^(#{1,6})\s+(.+)$/);
      if (match) {
        const level = match[1].length;
        const rawTitle = match[2].trim();
        const hasVariables = /\{\{|\{%/.test(rawTitle);
        
        outline.push({
          id: `tpl-heading-${headingCount}`,
          index: headingCount,
          lineIndex: index,
          level,
          rawTitle,
          text: rawTitle,
          isTemplate: true,
          hasVariables
        });
        headingCount++;
      }
    });
    return outline;
  }
  
  // Context B: Mode Previsualització o altres pestanyes (Document renderitzat processat amb bucles expandits)
  const renderedText = store.cleanMarkdown || store.renderedMarkdown || store.templateText || '';
  if (!renderedText) return [];

  const lines = renderedText.split(/\r?\n/);
  const outline = [];
  let headingCount = 0;

  lines.forEach((line, index) => {
    const match = line.match(/^(#{1,6})\s+(.+)$/);
    if (match) {
      const level = match[1].length;
      const rawTitle = match[2].trim();
      
      let cleanText = rawTitle
        .replace(/<[^>]*>/g, '')
        .replace(/[*_~`]/g, '')
        .trim();
        
      if (!cleanText) cleanText = rawTitle;

      outline.push({
        id: `rendered-heading-${headingCount}`,
        index: headingCount,
        lineIndex: index,
        level,
        rawTitle,
        text: cleanText,
        isTemplate: false,
        hasVariables: false
      });
      headingCount++;
    }
  });

  return outline;
});

// Desplaça la vista fins a un títol de l'esquema del document, adaptant-se si estem en mode plantilla o previsualització
const scrollToHeading = (item) => {
  if (item.isTemplate || store.activeTab === 'template') {
    // Mode Plantilla: Desplaça el cursor directament a l'editor Monaco / Codi
    if (store.activeTab !== 'template') {
      store.activeTab = 'template';
    }
    setTimeout(() => {
      if (store.editorActions && typeof store.editorActions.scrollToLine === 'function') {
        store.editorActions.scrollToLine(item);
      }
    }, 100);
  } else {
    // Mode Previsualització: Desplaça la vista fins al títol processat a l'HTML
    if (store.activeTab !== 'preview') {
      store.activeTab = 'preview';
    }
    setTimeout(() => {
      const previewEl = document.getElementById('previewHtml');
      if (previewEl) {
        const headings = Array.from(previewEl.querySelectorAll('h1, h2, h3, h4, h5, h6, .metadata-card-title'));
        if (headings.length > 0) {
          let target = headings[item.index];
          if (!target) {
            target = headings.find(h => h.textContent.includes(item.text));
          }
          if (target) {
            target.scrollIntoView({ behavior: 'smooth', block: 'start' });
            target.classList.add('heading-highlight');
            setTimeout(() => {
              target.classList.remove('heading-highlight');
            }, 2000);
          }
        }
      }
    }, 120);
  }
};

// Refresca la llista de projectes desats des de localStorage abans d'obrir el modal de gestió
const openProjectsModal = () => {
  savedProjectsList.value = JSON.parse(localStorage.getItem('savedProjectsList') || '["Default"]');
  isProjectsModalOpen.value = true;
};

// Crea un projecte nou en blanc: desa l'estat actual, neteja l'store i inicialitza la persistència del projecte nou
// Factoritzada fora de createNewProject (Fase 31) perquè
// joinCloudProjectAsNewLocalProject la reutilitzi tal qual: crea/inicialitza
// un projecte LOCAL nou en blanc i hi canvia -- mateixa neteja d'estat,
// mateix criteri de tancar primer qualsevol transport de col·laboració
// vinculat al projecte que es deixa. Assumeix que `cleanName` ja s'ha
// validat (no buit, no ja existent a savedProjectsList) -- responsabilitat
// de qui la crida.
const initializeAndSwitchToNewProject = async (cleanName) => {
  // Una sessió en viu (connectada o només capturant en silenci, Fase 16)
  // té els canals de plantilla/esquema/dades vinculats a
  // store.templateText/editorMetadata/excelJsonData -- deixar-los oberts en
  // canviar de projecte enviaria el contingut del projecte NOU a la sala/
  // doc del projecte ANTERIOR tan bon punt es netegi/reompli l'store més
  // avall. Incondicional (no només quan sessionStatus === 'connected'): des
  // de la Fase 16, un Y.Doc persistent pot estar capturant edicions locals
  // encara que la xarxa estigui desconnectada.
  await closeRealtimeForProject();
  // Mateix motiu per al tercer transport (Fase 25): el canal de dades al
  // núvol és d'AQUEST projecte local, no del que hi entra. Esperat (Fase
  // 27): si hi havia una edició local encara dins la finestra de debounce,
  // deactivateCloudSync() la puja ABANS de continuar -- si no l'esperéssim,
  // l'esborrat de store.* de més avall faria que la pujada capturés ja el
  // contingut (buit) del projecte NOU en lloc de l'últim contingut real del
  // projecte que es deixa.
  await deactivateCloudSync();

  pauseAutoRecording();
  if (window.__flushGlobalSave) window.__flushGlobalSave();

  // Save current project and active doc state before switching
  saveCurrentProject();
  saveCurrentDocumentState(currentProjectName.value, activeDocName.value);

  // Add to list
  const newList = [...savedProjectsList.value, cleanName];
  savedProjectsList.value = newList;
  localStorage.setItem('savedProjectsList', JSON.stringify(newList));

  // Clear Pinia store to start fresh
  store.clearLogs();
  store.excelJsonData = null;
  store.excelFileName = '';
  store.excelFileSize = 0;
  store.excelFile = null;
  store.editorMetadata = [];
  store.sheetInfo = [];
  store.hierarchySchema = {};
  store.issues = [];

  // Set as current project
  currentProjectName.value = cleanName;
  localStorage.setItem('currentProjectName', cleanName);
  resetHistoryState();

  // Initialize documents list for new project
  documentsList.value = ['Document Principal'];
  localStorage.setItem(`${cleanName}:documentsList`, JSON.stringify(['Document Principal']));
  activeDocName.value = 'Document Principal';
  localStorage.setItem(`${cleanName}:activeDocName`, 'Document Principal');

  // Load and save default blank states
  loadDocumentConfig(cleanName, 'Document Principal');
  saveCurrentProject();
  saveCurrentDocumentState(cleanName, 'Document Principal');

  // Initialize version history baseline for new project
  await loadHistory();
  if (historyData.value.length === 0) {
    createSnapshot('init', 'Punt de control inicial del projecte');
  }

  resumeAutoRecording();
};

const createNewProject = async () => {
  const name = prompt("Introdueix el nom del nou projecte:");
  if (!name) return;
  const cleanName = name.trim();
  if (!cleanName) return;

  if (savedProjectsList.value.includes(cleanName)) {
    alert("Ja existeix un projecte amb aquest nom.");
    return;
  }

  await initializeAndSwitchToNewProject(cleanName);
  isProjectsModalOpen.value = false;
  store.addLog(`Projecte '${cleanName}' creat i seleccionat correctament.`, 'success');
  // Fase 35: si ja hi ha sessió al núvol, aquest projecte nou (encara no
  // n'hi havia cap, per construcció) queda cobert pel mateix escombrat de
  // còpia de seguretat sense esperar al pròxim inici de sessió --
  // `tryAutoReconnectCloudSync` el vincula en viu de seguida si l'escombrat
  // l'ha pogut enllaçar sense cap xoc de nom.
  await syncWholeWorkspaceWithCloud();
  await tryAutoReconnectCloudSync(currentProjectName.value);
};

// Fase 31 (veure el pla): unir-se a un projecte al núvol -- des del camp
// d'enganxar un identificador o des del llistat "Projectes als quals tens
// accés" -- SEMPRE crea un projecte LOCAL nou amb el nom real del projecte
// al núvol (desduplicat contra els noms ja existents), mai sobreescriu el
// que ja tinguis obert. `docName` fixat a 'Document Principal' -- el
// projecte LOCAL nou sempre comença amb aquest únic document (igual que
// createNewProject), els altres (si n'hi ha) arriben tot seguit via el
// canal `documentsList` (Fase 28.2) un cop `joinCloudProject` connecti.
const joinCloudProjectAsNewLocalProject = async (projectId, remoteProjectName) => {
  const localName = dedupeProjectName(remoteProjectName, savedProjectsList.value);
  await initializeAndSwitchToNewProject(localName);
  await joinCloudProject(localName, projectId, 'Document Principal');
  bumpCloudLinkVersion();
  isCollabPanelOpen.value = false;
  store.addLog(`T'has unit al projecte al núvol '${remoteProjectName}' -- se n'ha creat una còpia local com a '${localName}'.`, 'success');
};

// Canvia de projecte actiu: desa l'estat del projecte anterior i restaura documents, dades Excel i fitxers binaris del nou
const loadProject = async (name) => {
  if (name === currentProjectName.value) {
    isProjectsModalOpen.value = false;
    return;
  }

  // Vegeu la mateixa nota a createNewProject (incloent per què s'espera
  // deactivateCloudSync(), Fase 27) -- el doc/sessió en viu (connectada o
  // només capturant en silenci, Fase 16) és del projecte que deixem ara, no
  // del que hi entra.
  await closeRealtimeForProject();
  await deactivateCloudSync();

  pauseAutoRecording();
  if (window.__flushGlobalSave) window.__flushGlobalSave();
  
  // Save current project and active doc state before switching
  saveCurrentProject();
  saveCurrentDocumentState(currentProjectName.value, activeDocName.value);
  
  currentProjectName.value = name;
  localStorage.setItem('currentProjectName', name);
  resetHistoryState();

  const list = localStorage.getItem(`${name}:documentsList`);
  documentsList.value = list ? JSON.parse(list) : ['Document Principal'];
  localStorage.setItem(`${name}:documentsList`, JSON.stringify(documentsList.value));
  
  const aDoc = localStorage.getItem(`${name}:activeDocName`) || 'Document Principal';
  activeDocName.value = aDoc;
  localStorage.setItem(`${name}:activeDocName`, aDoc);
  
  // Recover Excel fields & schemas from localStorage for this project
  const excelJsonData = localStorage.getItem(`${name}:excelJsonData`);
  const excelFileName = localStorage.getItem(`${name}:excelFileName`) || '';
  const excelFileSize = parseInt(localStorage.getItem(`${name}:excelFileSize`) || '0', 10);
  const editorMetadata = localStorage.getItem(`${name}:editorMetadata`);
  const sheetInfo = localStorage.getItem(`${name}:sheetInfo`);
  const hierarchySchema = localStorage.getItem(`${name}:hierarchySchema`);
  
  // Set Pinia store values
  store.excelJsonData = excelJsonData ? JSON.parse(excelJsonData) : null;
  store.excelFileName = excelFileName;
  store.excelFileSize = excelFileSize;
  store.editorMetadata = editorMetadata ? JSON.parse(editorMetadata) : [];
  store.sheetInfo = sheetInfo ? JSON.parse(sheetInfo) : [];
  store.hierarchySchema = hierarchySchema ? JSON.parse(hierarchySchema) : {};

  // Restore raw Excel File object from IndexedDB
  try {
    const excelBuf = await getBinaryFile(`${name}:excelFileBuffer`);
    if (excelBuf) {
      const fName = store.excelFileName || `${name}.xlsx`;
      store.excelFileName = fName;
      store.excelFileSize = excelBuf.byteLength;
      store.excelFile = new File([excelBuf], fName, { type: 'application/vnd.openxmlformats-officedocument.spreadsheetml.sheet' });
      
      try {
        if (!store.enginesReady) {
          await initEngines();
        }
        writeVirtualExcel(excelBuf);
        if (!store.excelJsonData || Object.keys(store.excelJsonData).length === 0 || !store.editorMetadata || store.editorMetadata.length === 0) {
          const parsedData = await parseExcel(excelBuf);
          if (parsedData._sheet_info) {
            store.sheetInfo = parsedData._sheet_info;
            delete parsedData._sheet_info;
          }
          if (parsedData.editor_metadata) {
            store.editorMetadata = parsedData.editor_metadata;
            delete parsedData.editor_metadata;
          }
          if (parsedData._hierarchy_schema) {
            delete parsedData._hierarchy_schema;
          }
          if (!store.excelJsonData || Object.keys(store.excelJsonData).length === 0) {
            store.excelJsonData = parsedData;
          }
          saveCurrentProject();
        }
      } catch (err) {
        console.warn("Error sincronitzant Excel al carregar projecte:", err);
      }
    } else {
      store.excelFile = null;
      if (store.enginesReady && window._pyodide) {
        try {
          if (window._pyodide.FS.analyzePath('/work/in.xlsx').exists) {
            window._pyodide.FS.unlink('/work/in.xlsx');
          }
          if (window._pyodide.FS.analyzePath('/work/in.json').exists) {
            window._pyodide.FS.unlink('/work/in.json');
          }
        } catch (_) {}
      }
    }
  } catch (e) {
    console.warn("Error restaurant Excel des d'IndexedDB:", e);
    store.excelFile = null;
  }

  // One-time cleanup of a data model saved before children stopped carrying
  // their own (redundant, driftable) copy of the parent-linking column --
  // see stripHierarchyRefKeys's own doc comment. A no-op on already-clean
  // data or when hierarchySchema isn't available yet.
  if (store.excelJsonData && store.hierarchySchema) {
    store.excelJsonData = stripHierarchyRefKeys(store.excelJsonData, store.hierarchySchema);
  }

  // Now load the active document configuration
  loadDocumentConfig(name, aDoc);

  // Load version history timeline for target project
  await loadHistory();
  if (historyData.value.length === 0) {
    createSnapshot('init', 'Punt de control inicial de la sessió');
  }

  // Fase 16: reprèn la captura d'edicions de plantilla encara que no hi
  // hagi cap sessió en viu activa (no-op si aquest projecte mai ha fet
  // servir la sessió en viu -- cap cost). Fase 15: reconnexió transparent a
  // la sessió en viu prèvia d'aquest projecte, si n'hi havia cap. Fase 27:
  // mateix criteri per al tercer transport (núvol). Totes DESPRÉS que
  // store.* ja tingui les dades del projecte nou (el bloc de dalt), ja que
  // adjunten de seguida els ponts de plantilla/esquema/dades.
  await resumeOfflineCapture(name, aDoc);
  await tryAutoReconnectRealtime(name);
  await tryAutoReconnectCloudSync(name);

  resumeAutoRecording();
  store.issues = [];
  store.addLog(`Projecte '${name}' carregat correctament amb ${documentsList.value.length} documents.`, 'success');
  isProjectsModalOpen.value = false;
};

// Elimina un projecte i totes les seves dades persistides (localStorage i IndexedDB), excepte 'Default'
const deleteProject = (name) => {
  if (name === 'Default') {
    alert("No es pot eliminar el projecte 'Default'.");
    return;
  }
  if (!confirm(`Segur que vols eliminar el projecte '${name}' i totes les seves dades del navegador?`)) {
    return;
  }
  
  // Clean localStorage keys
  const projDocs = JSON.parse(localStorage.getItem(`${name}:documentsList`) || '["Document Principal"]');
  projDocs.forEach(dName => {
    localStorage.removeItem(`${name}:doc:${dName}:templateText`);
    localStorage.removeItem(`${name}:doc:${dName}:templateFileName`);
    localStorage.removeItem(`${name}:doc:${dName}:templateFileSize`);
    localStorage.removeItem(`${name}:doc:${dName}:refDocFileName`);
    localStorage.removeItem(`${name}:doc:${dName}:refDocFileSize`);
    localStorage.removeItem(`${name}:doc:${dName}:refDocFileBase64`);
    localStorage.removeItem(`${name}:doc:${dName}:outNameDocx`);
    localStorage.removeItem(`${name}:doc:${dName}:outNameMd`);
    deleteBinaryFile(`${name}:doc:${dName}:refDocBuffer`);
  });
  localStorage.removeItem(`${name}:documentsList`);
  localStorage.removeItem(`${name}:activeDocName`);

  localStorage.removeItem(`${name}:excelJsonData`);
  localStorage.removeItem(`${name}:excelFileName`);
  localStorage.removeItem(`${name}:excelFileSize`);
  localStorage.removeItem(`${name}:excelFileBase64`);
  localStorage.removeItem(`${name}:editorMetadata`);
  localStorage.removeItem(`${name}:sheetInfo`);
  localStorage.removeItem(`${name}:hierarchySchema`);
  localStorage.removeItem(`${name}:version_history_v1`);
  deleteDbItem(`${name}:version_history_v1`);
  deleteBinaryFile(`${name}:excelFileBuffer`);
  
  // Remove from list
  const newList = savedProjectsList.value.filter(x => x !== name);
  savedProjectsList.value = newList;
  localStorage.setItem('savedProjectsList', JSON.stringify(newList));
  
  // If the active project was deleted, switch back to Default
  if (currentProjectName.value === name) {
    loadProject('Default');
  }
  
  store.addLog(`Projecte '${name}' eliminat.`, 'info');
};

const lastSavedStateCache = new Map();

// Escriu a localStorage només si el valor ha canviat respecte a l'últim desat, per evitar escriptures redundants
const setItemIfChanged = (key, value) => {
  const strVal = value !== null && value !== undefined ? String(value) : '';
  if (lastSavedStateCache.get(key) !== strVal) {
    localStorage.setItem(key, strVal);
    lastSavedStateCache.set(key, strVal);
  }
};

// Esborra una clau de localStorage (i de la cau) només si realment hi existeix, evitant operacions innecessàries
const removeItemIfExist = (key) => {
  if (localStorage.getItem(key) !== null || lastSavedStateCache.has(key)) {
    localStorage.removeItem(key);
    lastSavedStateCache.delete(key);
  }
};

// Reporta de manera visible (indicador 🔴 del Ribbon + registre d'activitat) qualsevol
// fallada en escriure a localStorage -- més que res QuotaExceededError, que abans
// (vegeu l'historial de git) es propagava com a excepció no capturada des de QUALSEVOL
// dels ~20 punts de crida a saveCurrentProject/saveCurrentDocumentState repartits per
// aquest fitxer (el $subscribe d'autodesat, "Desa" manual, els watchers de sincronització
// instantània de templateText/excelJsonData/editorMetadata, beforeunload...). El resultat
// era un desat que fallava en silenci sense cap avís -- i, com que l'excepció avortava la
// resta de la funció, ni tan sols les claus PRÈVIES a la que superava la quota (o el pas
// següent del watcher, com el registre diferencial de l'historial de versions) arribaven
// a executar-se -- típicament en enganxar una configuració gran a un projecte quan
// l'espai de localStorage de l'origen (compartit per tots els projectes desats) ja
// estava pràcticament esgotat.
const reportSaveError = (err, pName) => {
  saveStatus.value = 'error';
  const isQuotaError = err && (err.name === 'QuotaExceededError' || err.code === 22 || err.code === 1014);
  const message = isQuotaError
    ? "❌ No s'ha pogut desar: l'espai d'emmagatzematge local del navegador està ple. Esborreu algun projecte que ja no necessiteu des de 'Gestiona Projectes' i torneu-ho a provar -- fins que no ho feu, els canvis d'aquesta sessió NO estan desats."
    : `❌ No s'ha pogut desar el projecte${pName ? ` '${pName}'` : ''}: ${err?.message || err}`;
  store.addLog(message, 'error');
};

// Persisteix a localStorage l'estat compartit del projecte actiu (dades Excel, metadades i esquema de jerarquia).
// Mai llança: qualsevol fallada (típicament QuotaExceededError) es reporta via reportSaveError
// i es retorna `false`, perquè cap dels seus ~20 punts de crida hagi de recordar-se'n de capturar-la.
const saveCurrentProject = () => {
  const name = currentProjectName.value || localStorage.getItem('currentProjectName') || 'Default';
  if (!name) return true;
  try {
    localStorage.setItem('currentProjectName', name);

    if (store.excelJsonData) {
      localStorage.setItem(`${name}:excelJsonData`, JSON.stringify(store.excelJsonData));
    } else {
      localStorage.removeItem(`${name}:excelJsonData`);
    }
    localStorage.setItem(`${name}:excelFileName`, store.excelFileName || '');
    localStorage.setItem(`${name}:excelFileSize`, String(store.excelFileSize || '0'));
    localStorage.setItem(`${name}:editorMetadata`, JSON.stringify(store.editorMetadata || []));
    localStorage.setItem(`${name}:sheetInfo`, JSON.stringify(store.sheetInfo || []));
    localStorage.setItem(`${name}:hierarchySchema`, JSON.stringify(store.hierarchySchema || {}));
    return true;
  } catch (err) {
    reportSaveError(err, name);
    return false;
  }
};

// Carrega a l'store la configuració d'un document concret (plantilla, document de referència i noms de sortida)
const loadDocumentConfig = (pName, dName) => {
  const templateText = localStorage.getItem(`${pName}:doc:${dName}:templateText`) || '';
  const templateFileName = localStorage.getItem(`${pName}:doc:${dName}:templateFileName`) || '';
  const templateFileSize = parseInt(localStorage.getItem(`${pName}:doc:${dName}:templateFileSize`) || '0', 10);
  
  const refDocFileName = localStorage.getItem(`${pName}:doc:${dName}:refDocFileName`) || '';
  const refDocFileSize = parseInt(localStorage.getItem(`${pName}:doc:${dName}:refDocFileSize`) || '0', 10);

  const outNameDocx = localStorage.getItem(`${pName}:doc:${dName}:outNameDocx`) || 'memoria_justificativa.docx';
  const outNameMd = localStorage.getItem(`${pName}:doc:${dName}:outNameMd`) || 'memoria_justificativa.md';
  
  // Set store states
  store.templateText = templateText;
  store.templateFileName = templateFileName;
  store.templateFileSize = templateFileSize;
  if (templateFileName && templateText) {
    store.templateFile = new File([templateText], templateFileName, { type: 'text/markdown' });
  } else {
    store.templateFile = null;
  }
  
  store.refDocFileName = refDocFileName;
  store.refDocFileSize = refDocFileSize;
  store.refDocFile = null;

  // Asynchronously attempt IndexedDB binary restore for refDocFile
  getBinaryFile(`${pName}:doc:${dName}:refDocBuffer`).then((buf) => {
    if (buf && refDocFileName) {
      store.refDocFile = new File([buf], refDocFileName, { type: 'application/vnd.openxmlformats-officedocument.wordprocessingml.document' });
    }
  }).catch(() => {});
  
  store.outNameDocx = outNameDocx;
  store.outNameMd = outNameMd;
  store.renderedMarkdown = '';
};

// Canvia el document actiu dins del projecte, desant primer l'estat del document anterior
const switchActiveDocument = (newDocName) => {
  const pName = currentProjectName.value;
  const oldDocName = activeDocName.value;
  
  // 1. Save current document state first
  saveCurrentDocumentState(pName, oldDocName);
  
  // 2. Set new document name
  activeDocName.value = newDocName;
  localStorage.setItem(`${pName}:activeDocName`, newDocName);
  
  // 3. Load document state
  loadDocumentConfig(pName, newDocName);

  // Si hi ha una sessió en viu oberta, revincula-la al document nou (Fase
  // 11.2) -- no cal desconnectar-la, cada document té el seu propi Y.Text
  // dins la mateixa sala/projecte.
  switchRealtimeDocument(newDocName);
  // Mateix criteri per a la sincronització al núvol (Fase 26/28.3):
  // revincula els canals `template:<docName>`/`refDoc:<docName>` al
  // document nou, sense desconnectar res.
  bindCloudTemplateDocument(newDocName);
  bindCloudRefDocDocument(newDocName);

  store.addLog(`S'ha canviat al document '${newDocName}'.`, 'info');
};

// Persisteix l'estat del document actiu (plantilla, noms de sortida i binari de referència a IndexedDB).
// Mai llança, pel mateix motiu que saveCurrentProject (vegeu el seu comentari).
const saveCurrentDocumentState = (pName, dName) => {
  if (!pName || !dName) return true;

  try {
    setItemIfChanged(`${pName}:doc:${dName}:templateText`, store.templateText || '');
    setItemIfChanged(`${pName}:doc:${dName}:templateFileName`, store.templateFileName || '');
    setItemIfChanged(`${pName}:doc:${dName}:templateFileSize`, store.templateFileSize || '0');

    setItemIfChanged(`${pName}:doc:${dName}:refDocFileName`, store.refDocFileName || '');
    setItemIfChanged(`${pName}:doc:${dName}:refDocFileSize`, store.refDocFileSize || '0');

    setItemIfChanged(`${pName}:doc:${dName}:outNameDocx`, store.outNameDocx || '');
    setItemIfChanged(`${pName}:doc:${dName}:outNameMd`, store.outNameMd || '');
  } catch (err) {
    reportSaveError(err, pName);
    return false;
  }

  if (store.refDocFile) {
    store.refDocFile.arrayBuffer().then((buf) => {
      saveBinaryFile(`${pName}:doc:${dName}:refDocBuffer`, buf);
    }).catch(() => {});
  } else {
    deleteBinaryFile(`${pName}:doc:${dName}:refDocBuffer`);
    removeItemIfExist(`${pName}:doc:${dName}:refDocFileBase64`);
  }
  return true;
};

// Crea un document nou en blanc dins del projecte actiu i el converteix en el document actiu
const createNewDocument = () => {
  const name = prompt("Introdueix el nom del nou document (ex: Plec de Clàusules):");
  if (!name) return;
  const cleanName = name.trim();
  if (!cleanName) return;
  
  if (documentsList.value.includes(cleanName)) {
    alert("Ja existeix un document amb aquest nom en aquest projecte.");
    return;
  }
  
  const pName = currentProjectName.value;
  
  // Save current active doc state
  saveCurrentDocumentState(pName, activeDocName.value);
  
  // Update list
  const newList = [...documentsList.value, cleanName];
  documentsList.value = newList;
  localStorage.setItem(`${pName}:documentsList`, JSON.stringify(newList));
  
  // Set default blank state for new document
  localStorage.setItem(`${pName}:doc:${cleanName}:templateText`, '');
  localStorage.setItem(`${pName}:doc:${cleanName}:templateFileName`, '');
  localStorage.setItem(`${pName}:doc:${cleanName}:templateFileSize`, '0');
  localStorage.setItem(`${pName}:doc:${cleanName}:refDocFileName`, '');
  localStorage.setItem(`${pName}:doc:${cleanName}:refDocFileSize`, '0');
  
  const defaultFileBase = cleanName.toLowerCase().replace(/\s+/g, '_');
  localStorage.setItem(`${pName}:doc:${cleanName}:outNameDocx`, `${defaultFileBase}.docx`);
  localStorage.setItem(`${pName}:doc:${cleanName}:outNameMd`, `${defaultFileBase}.md`);
  
  // Switch to it
  activeDocName.value = cleanName;
  localStorage.setItem(`${pName}:activeDocName`, cleanName);
  loadDocumentConfig(pName, cleanName);
  switchRealtimeDocument(cleanName);
  bindCloudTemplateDocument(cleanName);
  bindCloudRefDocDocument(cleanName);

  store.addLog(`Document '${cleanName}' creat correctament.`, 'success');
};

// Elimina un document del projecte actiu i els seus fitxers associats, excepte el 'Document Principal'
const deleteDocument = (dName) => {
  if (dName === 'Document Principal') {
    alert("No es pot eliminar el 'Document Principal'.");
    return;
  }
  if (!confirm(`Segur que vols eliminar el document '${dName}' i tots els seus fitxers associats (plantilla i referència) d'aquest projecte?`)) {
    return;
  }
  
  const pName = currentProjectName.value;
  
  // Clean localStorage
  localStorage.removeItem(`${pName}:doc:${dName}:templateText`);
  localStorage.removeItem(`${pName}:doc:${dName}:templateFileName`);
  localStorage.removeItem(`${pName}:doc:${dName}:templateFileSize`);
  localStorage.removeItem(`${pName}:doc:${dName}:refDocFileName`);
  localStorage.removeItem(`${pName}:doc:${dName}:refDocFileSize`);
  localStorage.removeItem(`${pName}:doc:${dName}:refDocFileBase64`);
  localStorage.removeItem(`${pName}:doc:${dName}:outNameDocx`);
  localStorage.removeItem(`${pName}:doc:${dName}:outNameMd`);
  
  // Update list
  const newList = documentsList.value.filter(x => x !== dName);
  documentsList.value = newList;
  localStorage.setItem(`${pName}:documentsList`, JSON.stringify(newList));
  
  // If active was deleted, switch back to Document Principal
  if (activeDocName.value === dName) {
    activeDocName.value = 'Document Principal';
    localStorage.setItem(`${pName}:activeDocName`, 'Document Principal');
    loadDocumentConfig(pName, 'Document Principal');
    switchRealtimeDocument('Document Principal');
    bindCloudTemplateDocument('Document Principal');
    bindCloudRefDocDocument('Document Principal');
  }
  
  store.addLog(`Document '${dName}' eliminat d'aquest projecte.`, 'info');
};

const saveStatus = ref('saved'); // 'saved', 'modified', 'saving', 'error'
let autoSaveTimer = null;

// Executa el desat efectiu (projecte + document actiu) i actualitza l'indicador visual d'estat de desat.
// Retorna `true`/`false` en lloc de deixar que una excepció es propagui: saveCurrentProject/
// saveCurrentDocumentState escriuen a localStorage sense cap límit de mida propi, i
// localStorage.setItem llança QuotaExceededError si l'origen ja ha esgotat el seu espai
// (p. ex. després d'acumular diversos projectes amb models grans) -- abans, aquesta excepció
// no es capturava enlloc: avortava saveCurrentProject a mig fer (cap de les claus posteriors
// a la que fallava s'arribava a escriure), deixava l'indicador de desat encallat per sempre a
// "Desant..." i el desat, tant l'automàtic com el manual, fallava en silenci sense cap avís,
// fent creure a l'usuari que els canvis (p. ex. una configuració acabada d'enganxar) estaven
// desats quan en realitat mai havien arribat a escriure's.
const executeSave = () => {
  const pName = currentProjectName.value;
  const dName = activeDocName.value;
  if (!pName || !dName) return true;

  saveStatus.value = 'saving';

  // Save shared project state, then active document state -- neither throws
  // (see their own doc comments); a failure reports itself via
  // reportSaveError and just returns false.
  const projectOk = saveCurrentProject();
  const docOk = saveCurrentDocumentState(pName, dName);
  if (!projectOk || !docOk) return false;

  setTimeout(() => {
    if (saveStatus.value !== 'error') saveStatus.value = 'saved';
  }, 250);
  return true;
};

// Força un desat immediat (Ctrl+S o botó), cancel·lant el temporitzador d'autodesat pendent
const manualSave = () => {
  if (autoSaveTimer) clearTimeout(autoSaveTimer);
  if (executeSave()) {
    store.addLog(`✓ Canvis del document '${activeDocName.value}' desats correctament a la sessió local.`, 'success');
  }
};

// Autodesat / Persistència en LocalStorage via Pinia Subscription amb temporitzador configurable (per defecte 5 segons)
store.$subscribe((mutation, state) => {
  if (autoSaveTimer) clearTimeout(autoSaveTimer);
  const delayMs = Math.max(1, (store.config?.autoSaveDebounceSeconds || 5)) * 1000;
  autoSaveTimer = setTimeout(() => {
    saveStatus.value = 'modified';
    executeSave();
    autoSaveTimer = null;
  }, delayMs);
}, { detached: true });

window.__flushGlobalSave = () => {
  if (autoSaveTimer) {
    clearTimeout(autoSaveTimer);
    autoSaveTimer = null;
  }
  executeSave();
};

// Watch main active tab & isMaximized to persist
watch(() => store.activeTab, (newTab) => {
  const pName = currentProjectName.value;
  if (pName) {
    localStorage.setItem(`${pName}:activeTab`, newTab);
  }
});

watch(() => store.isMaximized, (newMax) => {
  const pName = currentProjectName.value;
  if (pName) {
    localStorage.setItem(`${pName}:isMaximized`, newMax ? 'true' : 'false');
  }
});

import JSZip from 'jszip';

const watchExcelFile = watch(() => store.excelFile, (newFile) => {
  const name = currentProjectName.value;
  if (!newFile && name) {
    localStorage.removeItem(`${name}:excelFileBase64`);
  }
});
const watchRefDocFile = watch(() => store.refDocFile, (newFile) => {
  const pName = currentProjectName.value;
  const dName = activeDocName.value;
  if (!newFile && pName && dName) {
    localStorage.removeItem(`${pName}:doc:${dName}:refDocFileBase64`);
  }
});

// Watch Excel JSON data reference changes for embedded editor_metadata sheet configs and hierarchy schema
watch(() => store.excelJsonData, (newVal) => {
  if (newVal) {
    if (newVal.editor_metadata) {
      store.editorMetadata = newVal.editor_metadata;
      delete newVal.editor_metadata;
    }
    if (newVal._sheet_info) {
      store.sheetInfo = newVal._sheet_info;
      delete newVal._sheet_info;
    }
    if (newVal._hierarchy_schema) {
      delete newVal._hierarchy_schema;
    }
  }
}, { immediate: true });

watch(() => store.hierarchySchema, (newSchema) => {
  if (newSchema && typeof newSchema === 'object' && Object.keys(newSchema).length > 0) {
    const pName = localStorage.getItem('currentProjectName') || 'Default';
    try {
      localStorage.setItem(`${pName}:hierarchySchema`, JSON.stringify(newSchema));
    } catch (err) {
      // This watcher persists eagerly and independently of saveCurrentProject
      // (executeSave), so it needs the same reportSaveError guard against a
      // full localStorage quota instead of throwing uncaught and going unnoticed.
      reportSaveError(err, pName);
    }
  }
}, { immediate: true, deep: true });

const triggerDownload = (url, filename) => {
  const a = document.createElement('a');
  a.href = url;
  a.download = filename;
  document.body.appendChild(a);
  a.click();
  document.body.removeChild(a);
  URL.revokeObjectURL(url);
};

// Restore data model configuration from original Excel spreadsheet
const restoreConfigFromExcel = async () => {
  store.addLog("Restaurant configuració del model de dades des del full de càlcul Excel...", "info");
  try {
    const pName = currentProjectName.value || localStorage.getItem('currentProjectName') || 'Default';
    let excelBuf = null;
    if (store.excelFile) {
      excelBuf = await store.excelFile.arrayBuffer();
    } else {
      excelBuf = await getBinaryFile(`${pName}:excelFileBuffer`);
    }
    if (!excelBuf) {
      store.addLog("No hi ha cap fitxer Excel carregat per restaurar la configuració.", "warning");
      alert("No s'ha trobat cap fitxer Excel associat al projecte per poder restaurar la configuració.");
      return false;
    }
    if (!store.enginesReady) {
      store.addLog("Inicialitzant motors WASM per processar el model Excel...", "info");
      await initEngines();
    }
    writeVirtualExcel(excelBuf);
    await parseExcel(excelBuf);
    const countMeta = (store.editorMetadata || []).length;
    const countSheets = (store.sheetInfo || []).length;
    saveCurrentProject();
    store.addLog(`Configuració restaurada des de l'Excel: ${countMeta} regles de metadades i ${countSheets} definicions de pestanyes.`, "success");
    alert(`S'ha restaurat amb èxit la configuració del model de dades des del full de càlcul Excel!\n\n• ${countMeta} regles de camps, tipus i fórmules (editor_metadata)\n• ${countSheets} estructures de fulls (_sheet_info)`);
    return true;
  } catch (err) {
    store.addLog(`Error en restaurar la configuració des de l'Excel: ${err.message}`, "error");
    alert(`Error al restaurar la configuració des de l'Excel: ${err.message}`);
    return false;
  }
};

// Builds the full project ZIP (template, schema, data) as a Blob, without
// triggering a download -- factored out of downloadAllProjectFiles() below
// so useCollabFolder.js's connectFolder() can reuse the exact same project
// snapshot when seeding a shared collaboration folder.
const buildProjectZipBlob = async () => {
  const pName = currentProjectName.value || 'projecte';
  const zip = new JSZip();

  // 1. Manifest file with project structure
  const manifest = {
    projectName: pName,
    activeDocName: activeDocName.value,
    documentsList: documentsList.value,
    excelFileName: store.excelFileName || `${pName}.xlsx`,
    created: new Date().toISOString()
  };
  zip.file("project.json", JSON.stringify(manifest, null, 2));

  // 2. Export updated Excel file (.xlsx) into the ZIP archive
  const xFileName = store.excelFileName || `${pName}.xlsx`;
  try {
    if (store.enginesReady && store.excelJsonData) {
      store.addLog("Generant fitxer Excel (.xlsx) actualitzat per al paquet ZIP...", "info");
      const excelBlob = await saveExcelData(store.excelJsonData);
      const excelBuffer = await excelBlob.arrayBuffer();
      zip.file(xFileName, excelBuffer);
    } else if (store.excelFile) {
      const excelBuffer = await store.excelFile.arrayBuffer();
      zip.file(xFileName, excelBuffer);
    } else {
      const idbBuf = await getBinaryFile(`${pName}:excelFileBuffer`);
      if (idbBuf) {
        zip.file(xFileName, idbBuf);
      }
    }
  } catch (e) {
    store.addLog(`Avís en incloure Excel al ZIP: ${e.message}`, 'warning');
    try {
      const idbBuf = await getBinaryFile(`${pName}:excelFileBuffer`);
      if (idbBuf) {
        zip.file(xFileName, idbBuf);
      }
    } catch (_) {}
  }

  // 3. Always include raw JSON data and schemas as a 100% fail-safe copy
  if (store.excelJsonData) {
    zip.file("dades_excel.json", JSON.stringify(store.excelJsonData, null, 2));
  }
  if (store.editorMetadata && store.editorMetadata.length > 0) {
    zip.file("editor_metadata.json", JSON.stringify(store.editorMetadata, null, 2));
  }
  if (store.hierarchySchema && Object.keys(store.hierarchySchema).length > 0) {
    zip.file("hierarchy_schema.json", JSON.stringify(store.hierarchySchema, null, 2));
  }

  // 4. Add all Documents (.md.j2 templates & .docx reference files)
  const docsFolder = zip.folder("documents");
  for (const docName of documentsList.value) {
    const cleanDocName = docName.replace(/[/\\?%*:|"<>]/g, '_');
    const tText = localStorage.getItem(`${pName}:doc:${docName}:templateText`);
    const tFileName = localStorage.getItem(`${pName}:doc:${docName}:templateFileName`) || `${cleanDocName}.md.j2`;
    const rFileName = localStorage.getItem(`${pName}:doc:${docName}:refDocFileName`);

    if (tText !== null && tText !== undefined) {
      docsFolder.file(tFileName, tText);
    }

    const rBuf = await getBinaryFile(`${pName}:doc:${docName}:refDocBuffer`);
    if (rBuf && rFileName) {
      docsFolder.file(rFileName, rBuf);
    }
  }

  return await zip.generateAsync({ type: "blob" });
};

// Export entire project into a portable ZIP archive
const downloadAllProjectFiles = async () => {
  const pName = currentProjectName.value || 'projecte';
  store.addLog(`Generant paquet ZIP complet del projecte '${pName}'...`, 'info');
  try {
    const content = await buildProjectZipBlob();
    const url = URL.createObjectURL(content);
    triggerDownload(url, `projecte_${pName}.zip`);
    store.addLog(`Paquet ZIP del projecte '${pName}' descarregat satisfactòriament.`, 'success');
  } catch (err) {
    store.addLog(`Error al generar el paquet ZIP del projecte: ${err.message}`, 'error');
    alert(`Error al generar el paquet ZIP: ${err.message}`);
  }
};

// Import a complete project from a uploaded ZIP archive
const importProjectZip = async (file) => {
  store.addLog(`Descomprimint i restaurant projecte des del fitxer ZIP '${file.name}'...`, 'info');
  try {
    const zip = await JSZip.loadAsync(file);
    
    const manifestFile = zip.file("project.json");
    let manifest = {};
    if (manifestFile) {
      const text = await manifestFile.async("string");
      try {
        manifest = JSON.parse(text);
      } catch (_) {}
    }

    let pName = manifest.projectName || file.name.replace(/\.zip$/i, '');
    pName = pName.replace(/[^a-zA-Z0-9_\-\s]/g, '_');

    // Mateixa nota que a createNewProject/loadProject: una sessió en viu o
    // una sincronització al núvol connectades són del projecte que es deixa
    // ARA (`currentProjectName.value`, encara no reassignat en aquest punt),
    // no del que s'acaba d'importar -- si no s'aturessin aquí, el contingut
    // del projecte IMPORTAT es propagaria cap als canals del projecte
    // ANTERIOR tan bon punt es netegi/reompli l'store més avall (bug trobat
    // en revisar l'abast de la Fase 28: aquesta funció no ho feia, a
    // diferència de les altres dues formes de canviar de projecte).
    await closeRealtimeForProject();
    await deactivateCloudSync();

    // Flush current active project state before switching
    if (currentProjectName.value && activeDocName.value) {
      saveCurrentProject();
      saveCurrentDocumentState(currentProjectName.value, activeDocName.value);
    }

    if (!savedProjectsList.value.includes(pName)) {
      savedProjectsList.value.push(pName);
      localStorage.setItem('savedProjectsList', JSON.stringify(savedProjectsList.value));
    }
    currentProjectName.value = pName;
    localStorage.setItem('currentProjectName', pName);
    resetHistoryState();

    const docsList = manifest.documentsList || ['Document Principal'];
    documentsList.value = docsList;
    localStorage.setItem(`${pName}:documentsList`, JSON.stringify(docsList));

    const aDoc = manifest.activeDocName || docsList[0] || 'Document Principal';
    activeDocName.value = aDoc;
    localStorage.setItem(`${pName}:activeDocName`, aDoc);

    // Extract Templates and Reference DOCX files
    for (const docName of docsList) {
      const cleanDocName = docName.replace(/[/\\?%*:|"<>]/g, '_');
      
      let tFile = zip.file(`documents/${cleanDocName}.md.j2`) || zip.file(`documents/${docName}.md.j2`);
      if (!tFile) {
        const matches = Object.keys(zip.files).filter(f => f.startsWith('documents/') && (f.endsWith(`/${cleanDocName}.md.j2`) || f.endsWith(`/${docName}.md.j2`) || f.endsWith('.md.j2') || f.endsWith('.j2') || f.endsWith('.md')));
        if (matches.length > 0) tFile = zip.files[matches[0]];
      }

      if (tFile) {
        const tContent = await tFile.async("string");
        localStorage.setItem(`${pName}:doc:${docName}:templateText`, tContent);
        localStorage.setItem(`${pName}:doc:${docName}:templateFileName`, tFile.name.split('/').pop());
        localStorage.setItem(`${pName}:doc:${docName}:templateFileSize`, String(tContent.length));
      }

      const refMatches = Object.keys(zip.files).filter(f => f.startsWith('documents/') && f.endsWith('.docx'));
      if (refMatches.length > 0) {
        const rFile = zip.files[refMatches[0]];
        const rBuf = await rFile.async("arraybuffer");
        await saveBinaryFile(`${pName}:doc:${docName}:refDocBuffer`, rBuf);
        localStorage.setItem(`${pName}:doc:${docName}:refDocFileName`, rFile.name.split('/').pop());
        localStorage.setItem(`${pName}:doc:${docName}:refDocFileSize`, String(rBuf.byteLength));
      }
    }

    // Extract raw JSON data & metadata if present in zip
    let hasJsonData = false;
    let trustedJsonData = null;
    const jsonFile = zip.file("dades_excel.json");
    if (jsonFile) {
      const jText = await jsonFile.async("string");
      try {
        const jData = JSON.parse(jText);
        store.excelJsonData = jData;
        trustedJsonData = jData;
        localStorage.setItem(`${pName}:excelJsonData`, jText);
        hasJsonData = true;
      } catch (_) {}
    }

    let hasMetaData = false;
    let trustedMetaData = null;
    const metaFile = zip.file("editor_metadata.json");
    if (metaFile) {
      const mText = await metaFile.async("string");
      try {
        const mData = JSON.parse(mText);
        store.editorMetadata = mData;
        trustedMetaData = mData;
        localStorage.setItem(`${pName}:editorMetadata`, mText);
        hasMetaData = true;
      } catch (_) {}
    }

    // Process Excel spreadsheet if included
    const excelFiles = Object.keys(zip.files).filter(f => f.endsWith('.xlsx') && !f.startsWith('__MACOSX'));
    if (excelFiles.length > 0) {
      const xFileName = excelFiles[0];
      const xBuffer = await zip.files[xFileName].async("arraybuffer");
      store.excelFileName = xFileName;
      store.excelFileSize = xBuffer.byteLength;
      localStorage.setItem(`${pName}:excelFileName`, xFileName);
      localStorage.setItem(`${pName}:excelFileSize`, String(xBuffer.byteLength));

      await saveBinaryFile(`${pName}:excelFileBuffer`, xBuffer);
      const excelFileObj = new File([xBuffer], xFileName, { type: "application/vnd.openxmlformats-officedocument.spreadsheetml.sheet" });
      store.excelFile = excelFileObj;
      captureExcelFileIfChanged();

      try {
        if (!store.enginesReady) {
          store.addLog("Inicialitzant motors WASM per processar l'Excel...", "info");
          await initEngines();
        }
        writeVirtualExcel(xBuffer);
        // parseExcel() is still called unconditionally for its side effects
        // (sets store.hierarchySchema, primes Pyodide's virtual filesystem
        // for later actions like "Restaura de l'Excel") -- but it ALSO
        // unconditionally overwrites store.excelJsonData itself as part of
        // its own body, before we ever get a chance to look at its return
        // value. When dades_excel.json was already loaded above, that
        // overwrite must be undone right after: dades_excel.json is a
        // direct serialization of the app's own live state, always
        // complete, while the bundled .xlsx is only as complete as
        // openpyxl's cached formula values -- which for a Computed-type
        // field (never overwritten with its literal value -- see
        // update_excel_from_json's complex-formula preservation, the same
        // mechanism test_05 in test_excel_python_engine.py covers) stay
        // blank until a real spreadsheet app has opened and recalculated
        // the file. Silently replacing correct budget totals with
        // blanks/zeros from those uncached formula cells was the actual
        // direct cause of the "pressupost deixa de calcular-se
        // correctament" bug reported after importing a ZIP.
        await parseExcel(xBuffer);
        if (hasJsonData) {
          store.excelJsonData = trustedJsonData;
        } else {
          localStorage.setItem(`${pName}:excelJsonData`, JSON.stringify(store.excelJsonData));
        }
        // Same problem, same fix, for editor_metadata.json: parseExcel()
        // ALSO unconditionally overwrites store.editorMetadata as a side
        // effect (useWasmEngines.js). Its Excel-derived version used to
        // silently drop a group's own viewMode/visibleColumns configuration
        // (the "vista taula/formulari" set up per group) -- excel_io.py now
        // writes/reads those two columns too, but a ZIP built by an older
        // version of the app before that fix still has a bundled .xlsx
        // missing them, so restoring from the trusted JSON here is the
        // belt-and-braces fix for BOTH cases (old ZIPs, and the general
        // "don't let an Excel re-parse clobber data we already trust" issue).
        if (hasMetaData) {
          store.editorMetadata = trustedMetaData;
        } else {
          localStorage.setItem(`${pName}:editorMetadata`, JSON.stringify(store.editorMetadata || []));
        }
      } catch (parseErr) {
        console.warn("Avís en processar Excel del paquet ZIP:", parseErr);
      }
    }

    // One-time cleanup of a data model saved before children stopped
    // carrying their own (redundant, driftable) copy of the parent-linking
    // column -- see stripHierarchyRefKeys's own doc comment. Needed here
    // too (not just loadProject): a ZIP without an embedded .xlsx skips the
    // parseExcel() call above entirely, so dades_excel.json's raw content
    // (possibly saved by an older version of the app) is used as-is.
    if (store.excelJsonData && store.hierarchySchema) {
      store.excelJsonData = stripHierarchyRefKeys(store.excelJsonData, store.hierarchySchema);
    }

    loadDocumentConfig(pName, aDoc);
    saveCurrentProject();
    await loadHistory();
    if (historyData.value.length === 0) {
      createSnapshot('init', 'Projecte importat des de ZIP');
    }
    isProjectsModalOpen.value = false;

    store.addLog(`Projecte '${pName}' restaurat correctament des del fitxer ZIP.`, 'success');
    alert(`El projecte '${pName}' s'ha carregat i restaurat satisfactòriament!`);
    // Fase 40: a diferència de createNewProject (que SEMPRE crea un nom
    // genuïnament nou -- rebutja noms ja existents abans d'arribar aquí),
    // importar un ZIP sovint reutilitza el nom d'un projecte que JA estava
    // sincronitzat al núvol (el cas d'ús real de "restaura una còpia de
    // seguretat"). Si es deixés que `tryAutoReconnectCloudSync` de sota es
    // limités a reconnectar (`seed:false`), el primer `onSnapshot` del
    // canal aplicaria la instantània VELLA del núvol per sobre del
    // contingut acabat d'importar -- bug real reportat per l'usuari
    // ("la configuració de la visualització de dades, les fórmules, les
    // etiquetes deixen de funcionar correctament" just després d'importar
    // un ZIP sobre un projecte ja sincronitzat). Cal sobreescriure el
    // núvol amb el contingut acabat d'importar ABANS de tornar a
    // connectar-s'hi -- mateixa primitiva que l'opció (b) de la resolució
    // de conflictes (Fase 36), aquí aplicada automàticament perquè
    // restaurar un ZIP és, per definició, una substitució volguda del
    // contingut.
    const existingCloudId = localStorage.getItem(`${pName}:cloudProjectId`);
    if (existingCloudId) {
      try {
        const freshSnapshot = await readLocalProjectSnapshot(pName);
        await overwriteCloudProjectContent(existingCloudId, freshSnapshot);
        store.addLog(`El projecte al núvol s'ha actualitzat amb el contingut acabat d'importar del ZIP.`, 'info');
      } catch (e) {
        store.addLog(`Error en actualitzar el projecte al núvol amb el contingut del ZIP: ${e.message}`, 'warning');
      }
    }
    // Fase 35: mateix criteri que createNewProject -- si ja hi ha sessió al
    // núvol, aquest projecte (nou o sobreescrit) queda cobert de seguida.
    await syncWholeWorkspaceWithCloud();
    await tryAutoReconnectCloudSync(pName);
  } catch (err) {
    store.addLog(`Error al carregar el paquet ZIP: ${err.message}`, 'error');
    alert(`Error al carregar el paquet ZIP del projecte: ${err.message}`);
  }
};

onMounted(async () => {
  // Ensure default project is loaded if it's the first run
  if (!savedProjectsList.value.includes(currentProjectName.value)) {
    currentProjectName.value = 'Default';
    localStorage.setItem('currentProjectName', 'Default');
  }
  
  const pName = currentProjectName.value;
  
  // Load documents list and active document name
  const list = localStorage.getItem(`${pName}:documentsList`);
  documentsList.value = list ? JSON.parse(list) : ['Document Principal'];
  localStorage.setItem(`${pName}:documentsList`, JSON.stringify(documentsList.value));
  
  const aDoc = localStorage.getItem(`${pName}:activeDocName`) || 'Document Principal';
  activeDocName.value = aDoc;
  localStorage.setItem(`${pName}:activeDocName`, aDoc);
  
  // Restore active document states immediately (template text, ref document)
  loadDocumentConfig(pName, aDoc);
  
  // Restore Excel fields for current project
  const excelFileName = localStorage.getItem(`${pName}:excelFileName`) || '';
  const excelFileSize = parseInt(localStorage.getItem(`${pName}:excelFileSize`) || '0', 10);
  store.excelFileName = excelFileName;
  store.excelFileSize = excelFileSize;

  // Restore Excel sheets JSON data
  const excelJsonData = localStorage.getItem(`${pName}:excelJsonData`);
  if (excelJsonData) {
    try {
      store.excelJsonData = JSON.parse(excelJsonData);
    } catch (_) {}
  }
  
  const editorMetadata = localStorage.getItem(`${pName}:editorMetadata`);
  if (editorMetadata) {
    try {
      store.editorMetadata = JSON.parse(editorMetadata);
    } catch (_) {}
  }

  // Restore active document states (template text, ref document)
  loadDocumentConfig(pName, aDoc);

  // Restore raw Excel File object from IndexedDB
  try {
    const excelBuf = await getBinaryFile(`${pName}:excelFileBuffer`);
    if (excelBuf) {
      const fName = store.excelFileName || `${pName}.xlsx`;
      store.excelFileName = fName;
      store.excelFileSize = excelBuf.byteLength;
      const file = new File([excelBuf], fName, { type: 'application/vnd.openxmlformats-officedocument.spreadsheetml.sheet' });
      store.excelFile = file;
      if (store.enginesReady) {
        writeVirtualExcel(excelBuf);
      }
    }
  } catch (e) {
    console.warn("Error restaurant Excel des d'IndexedDB:", e);
  }

  if (store.excelJsonData || store.templateText) {
    store.addLog(`Projecte '${pName}' restaurat correctament amb el document '${aDoc}'.`, "success");
  }
  
  // Tecles de drecera (Ctrl+S per desar manualment)
  window.addEventListener('keydown', (e) => {
    if ((e.ctrlKey || e.metaKey) && e.key.toLowerCase() === 's') {
      e.preventDefault();
      manualSave();
    }
  });

  // Autodesat abans de tancar o recarregar la pestanya
  window.addEventListener('beforeunload', () => {
    if (currentProjectName.value && activeDocName.value) {
      saveCurrentProject();
      saveCurrentDocumentState(currentProjectName.value, activeDocName.value);
    }
  });

  window.__openExcelHierarchyModal = openHierarchyModal;
  window.__openVersionHistoryModal = () => { isHistoryModalOpen.value = true; };
  window.__restoreConfigFromExcel = restoreConfigFromExcel;

  // Version History Initialization & Automatic Hourly Checkpoint Tracking
  await loadHistory();
  if (historyData.value.length === 0 && (store.excelJsonData || store.templateText)) {
    createSnapshot('init', 'Punt de control inicial de la sessió');
  }

  // Active periodic hourly check timer
  startHourlyCheckInterval();

  // Resume a previously connected collaboration folder for this project, if
  // any -- silent unless the browser needs a fresh permission grant (see
  // useCollabFolder.js's reconnectFolder doc comment).
  await reconnectCollabFolder();

  // Fase 16: reprèn la captura d'edicions de plantilla encara que no hi
  // hagi cap sessió en viu activa (no-op si aquest projecte mai ha fet
  // servir la sessió en viu). Fase 15: reconnexió transparent a la sessió
  // en viu prèvia d'aquest projecte, si n'hi havia cap. Fase 27: mateix
  // criteri per al tercer transport (núvol) -- aquí `cloudCurrentUser`
  // encara no ha tingut temps de resoldre's (és asíncron), però la crida
  // és igualment segura: si encara no hi ha sessió de Firebase,
  // tryAutoReconnectCloudSync no fa res i el watcher de cloudCurrentUser
  // (definit més amunt) ho reintentarà quan es resolgui.
  await resumeOfflineCapture(pName, aDoc);
  await tryAutoReconnectRealtime(pName);
  await tryAutoReconnectCloudSync(pName);

  // Watchers for automatic change differential recording (debounced by autoSaveDebounceSeconds) and instant localStorage sync
  watch(() => store.templateText, () => {
    saveCurrentProject();
    triggerDebouncedRecord('Modificació a la plantilla Jinja2');
  });
  watch(() => store.excelJsonData, () => {
    saveCurrentProject();
    triggerDebouncedRecord('Modificació a les dades del model Excel');
  }, { deep: true });
  watch(() => store.editorMetadata, () => {
    saveCurrentProject();
    triggerDebouncedRecord('Modificació a l\'esquema de metadades');
  }, { deep: true });
  watch(() => store.sheetInfo, () => {
    saveCurrentProject();
  }, { deep: true });

  if (!store.dataActions) store.dataActions = {};
  store.dataActions.restoreConfigFromExcel = restoreConfigFromExcel;

  // Inicialitza automàticament els motors WASM al carregar la pàgina
  try {
    await initEngines();
    const pName = currentProjectName.value || localStorage.getItem('currentProjectName') || 'Default';
    const excelBuf = await getBinaryFile(`${pName}:excelFileBuffer`);
    if (excelBuf) {
      writeVirtualExcel(excelBuf);
      if (!store.excelJsonData || Object.keys(store.excelJsonData).length === 0 || !store.editorMetadata || store.editorMetadata.length === 0) {
        try {
          const parsedData = await parseExcel(excelBuf);
          if (parsedData._sheet_info) {
            store.sheetInfo = parsedData._sheet_info;
            delete parsedData._sheet_info;
          }
          if (parsedData.editor_metadata) {
            store.editorMetadata = parsedData.editor_metadata;
            delete parsedData.editor_metadata;
          }
          if (parsedData._hierarchy_schema) {
            delete parsedData._hierarchy_schema;
          }
          if (!store.excelJsonData || Object.keys(store.excelJsonData).length === 0) {
            store.excelJsonData = parsedData;
          }
          saveCurrentProject();
        } catch (err) {
          console.warn("Error re-processant Excel inicial:", err);
        }
      }
    }
  } catch (err) {
    isTerminalOpen.value = true;
  }
});

// Torna a processar l'Excel ja desat del projecte amb el motor WASM, per resincronitzar el model de dades sense re-pujar el fitxer
const reprocessExcelFile = async () => {
  const pName = currentProjectName.value || localStorage.getItem('currentProjectName') || 'Default';
  const excelBuf = await getBinaryFile(`${pName}:excelFileBuffer`);
  if (!excelBuf) {
    store.addLog("No hi ha cap fitxer Excel desat al projecte per re-processar.", "warning");
    return;
  }
  if (!store.enginesReady) {
    store.addLog("Els motors WASM encara s'estan inicialitzant.", "warning");
    return;
  }
  try {
    store.addLog("Re-processant el fitxer Excel amb el motor Python WASM...", "info");
    writeVirtualExcel(excelBuf);
    const parsedData = await parseExcel(excelBuf);
    if (parsedData._sheet_info) {
      store.sheetInfo = parsedData._sheet_info;
      delete parsedData._sheet_info;
    }
    if (parsedData.editor_metadata) {
      store.editorMetadata = parsedData.editor_metadata;
      delete parsedData.editor_metadata;
    }
    if (parsedData._hierarchy_schema) {
      delete parsedData._hierarchy_schema;
    }
    store.excelJsonData = parsedData;
    saveCurrentProject();
    store.addLog("Excel re-processat i model de dades sincronitzat correctament.", "success");
  } catch (err) {
    store.addLog(`Error al re-processar l'Excel: ${err.message}`, "error");
  }
};

const showWarningModal = ref(false);
const pendingFile = ref(null);
const isDownloadingExcel = ref(false);

const closeWarning = () => {
  showWarningModal.value = false;
  pendingFile.value = null;
};

// Confirma la substitució de les dades Excel existents (des del modal d'avís) i processa el fitxer pendent
const confirmOverwrite = async () => {
  if (pendingFile.value) {
    await processExcelFile(pendingFile.value);
  }
  showWarningModal.value = false;
  pendingFile.value = null;
};

const downloadBackupJson = () => {
  const jsonStr = JSON.stringify(store.excelJsonData, null, 2);
  const blob = new Blob([jsonStr], { type: 'application/json' });
  const url = URL.createObjectURL(blob);
  const a = document.createElement('a');
  a.href = url;
  a.download = `copia_seguretat_dades_${store.excelFileName.replace('.xlsx', '') || 'contractes'}.json`;
  document.body.appendChild(a);
  a.click();
  document.body.removeChild(a);
  URL.revokeObjectURL(url);
  store.addLog("Còpia de seguretat en format JSON descarregada correctament.", "success");
};

// Genera i descarrega una còpia de seguretat en format Excel de les dades actuals del model, independent del pipeline de generació
const downloadBackupExcel = async () => {
  if (isDownloadingExcel.value) return;
  isDownloadingExcel.value = true;
  try {
    store.addLog("Generant fitxer Excel de còpia de seguretat...", "info");
    const blob = await saveExcelData(store.excelJsonData);
    const url = URL.createObjectURL(blob);
    const a = document.createElement('a');
    a.href = url;
    a.download = store.excelFileName || 'fitxer_modificat.xlsx';
    document.body.appendChild(a);
    a.click();
    document.body.removeChild(a);
    URL.revokeObjectURL(url);
    store.addLog("Còpia de seguretat en format Excel descarregada correctament.", "success");
  } catch (err) {
    store.addLog(`Error al generar còpia de seguretat Excel: ${err.message}`, "error");
    alert(`Error al generar còpia de seguretat Excel: ${err.message}`);
  } finally {
    isDownloadingExcel.value = false;
  }
};

// Vincula un fitxer Excel només com a plantilla de referència (per exemple, per a fórmules), sense sobreescriure les dades del projecte
const bindExcelAsTemplateOnly = async (file) => {
  if (!file) return;
  store.setExcelFile(file);
  const buffer = await file.arrayBuffer();
  const pName = currentProjectName.value || 'Default';
  
  // Save raw ArrayBuffer in IndexedDB
  await saveBinaryFile(`${pName}:excelFileBuffer`, buffer);
  saveCurrentProject();
  captureExcelFileIfChanged();

  try {
    if (!store.enginesReady) {
      await initEngines();
    }
    writeVirtualExcel(buffer);
    store.addLog(`Fitxer Excel plantilla '${file.name}' vinculat satisfactòriament. S'han conservat intactes totes les dades del projecte.`, "success");
  } catch (e) {
    console.warn("Error escrivint virtual FS in.xlsx:", e);
  }
  showWarningModal.value = false;
  pendingFile.value = null;
};

const isHierarchyModalOpen = ref(false);
const hierarchyRows = ref([]);
const savingHierarchy = ref(false);

// Obté les capçaleres (columnes) d'una fila de l'esquema de jerarquia, deduint-les de les dades Excel si no estan explícites
const getRowHeaders = (row) => {
  if (row.headers && row.headers.length > 0) return row.headers;
  if (!store.excelJsonData) return [];
  const fullPath = row.parent_path ? `${row.parent_path}.${row.clean_name}` : row.clean_name;
  const data = store.excelJsonData[fullPath] || store.excelJsonData[row.raw_name];
  if (Array.isArray(data) && data.length > 0 && typeof data[0] === 'object') {
    return Object.keys(data[0]);
  } else if (data && typeof data === 'object' && !Array.isArray(data)) {
    return Object.keys(data);
  }
  return [];
};

// Localitza la fila pare d'una entrada de la jerarquia i en retorna les seves capçaleres
const getParentHeadersFor = (row) => {
  if (!row.parent_path) return [];
  const parentRow = hierarchyRows.value.find(p => {
    const pFull = p.parent_path ? `${p.parent_path}.${p.clean_name}` : p.clean_name;
    return pFull === row.parent_path;
  });
  return parentRow ? getRowHeaders(parentRow) : [];
};

// Construeix les files editables del modal de jerarquia a partir de l'esquema Excel i autodetecta claus pare-fill per defecte
const openHierarchyModal = () => {
  if (!store.excelJsonData) {
    alert("Primer heu de carregar un fitxer Excel.");
    return;
  }
  const infoList = store.sheetInfo && store.sheetInfo.length > 0 ? store.sheetInfo : (store.excelJsonData ? store.excelJsonData._sheet_info : null);
  if (infoList && Array.isArray(infoList)) {
    hierarchyRows.value = infoList.map(item => ({
      raw_name: item.raw_name,
      prefix: item.prefix || '',
      clean_name: item.clean_name || '',
      parent_path: item.parent_path || '',
      kind: item.kind || 'tabular',
      headers: item.headers || [],
      parent_ref_key: item.parent_ref_key || '',
      child_ref_key: item.child_ref_key || ''
    }));
  } else {
    const keys = Object.keys(store.excelJsonData).filter(k => k !== 'editor_metadata' && k !== '_hierarchy_schema' && k !== '_sheet_info');
    hierarchyRows.value = keys.map(k => {
      const parts = k.split('.');
      return {
        raw_name: k,
        prefix: k.toUpperCase().startsWith('OUT_') ? 'OUT_' : '',
        clean_name: parts[parts.length - 1],
        parent_path: parts.slice(0, -1).join('.'),
        kind: Array.isArray(store.excelJsonData[k]) ? 'tabular' : 'kv',
        headers: [],
        parent_ref_key: '',
        child_ref_key: ''
      };
    });
  }

  // Auto-detect default parent and child ref keys if not explicitly set
  hierarchyRows.value.forEach(row => {
    if (row.parent_path) {
      const parentRow = hierarchyRows.value.find(p => {
        const pFull = p.parent_path ? `${p.parent_path}.${p.clean_name}` : p.clean_name;
        return pFull === row.parent_path;
      });
      
      if (parentRow) {
        const parentHeaders = getRowHeaders(parentRow);
        const childHeaders = row.headers || [];
        
        if (!row.parent_ref_key && parentHeaders.length > 0) {
          const common = childHeaders.filter(ch => parentHeaders.includes(ch));
          const idCommon = common.filter(ch => ['id', 'codi', 'code', 'ref', 'key', 'num'].some(t => ch.toLowerCase().includes(t)));
          row.parent_ref_key = idCommon[0] || common[0] || parentHeaders[0] || '';
        }
        if (!row.child_ref_key && childHeaders.length > 0) {
          if (childHeaders.includes(row.parent_ref_key)) {
            row.child_ref_key = row.parent_ref_key;
          } else {
            const common = childHeaders.filter(ch => parentHeaders.includes(ch));
            const idCommon = common.filter(ch => ['id', 'codi', 'code', 'ref', 'key', 'num'].some(t => ch.toLowerCase().includes(t)));
            row.child_ref_key = idCommon[0] || common[0] || childHeaders[0] || '';
          }
        }
      }
    }
  });

  isHierarchyModalOpen.value = true;
};

// Genera la llista d'opcions de "pare" disponibles per al selector del modal de jerarquia, excloent la fila actual
const getAvailableParents = (currentRawName) => {
  return hierarchyRows.value
    .filter(row => row.raw_name !== currentRawName)
    .map(row => {
      const full = row.parent_path ? `${row.parent_path}.${row.clean_name}` : row.clean_name;
      return {
        path: full,
        label: `${row.clean_name} (${full})`
      };
    });
};

const computeJinjaPath = (row) => {
  if (!row.clean_name) return '';
  return row.parent_path ? `${row.parent_path}.${row.clean_name}` : row.clean_name;
};

// Aplica els canvis del modal de jerarquia (renombraments i claus pare-fill) i els desa directament a l'Excel
const applyHierarchyChanges = async () => {
  savingHierarchy.value = true;
  try {
    const renamesMap = {};
    const customKeysMap = {};

    for (const item of hierarchyRows.value) {
      const fullPath = item.parent_path ? `${item.parent_path}.${item.clean_name}` : item.clean_name;
      const expectedRaw = item.prefix ? `${item.prefix}${fullPath}` : fullPath;
      if (expectedRaw !== item.raw_name) {
        renamesMap[item.raw_name] = expectedRaw;
      }

      if (item.parent_path && item.parent_ref_key && item.child_ref_key) {
        customKeysMap[fullPath] = {
          parent_key: item.parent_ref_key,
          child_key: item.child_ref_key
        };
      }
    }
    
    const configPayload = {
      renames: renamesMap,
      custom_keys: customKeysMap
    };

    await saveExcelHierarchy(configPayload);
    saveCurrentProject();
    store.addLog("S'ha desat la nova jerarquia i les relacions de columnes pare-fill a l'Excel.", "success");
    isHierarchyModalOpen.value = false;
  } catch (e) {
    store.addLog(`Error desant la jerarquia de l'Excel: ${e.message}`, "error");
    alert(`Error desant la jerarquia de l'Excel: ${e.message}`);
  } finally {
    savingHierarchy.value = false;
  }
};

// Processa un fitxer Excel nou: el persisteix a IndexedDB i l'analitza amb el motor WASM per generar el model de dades
const processExcelFile = async (file) => {
  store.setExcelFile(file);
  const buffer = await file.arrayBuffer();
  const pName = currentProjectName.value || 'Default';
  
  // Store raw ArrayBuffer in IndexedDB for 100% persistent reload
  await saveBinaryFile(`${pName}:excelFileBuffer`, buffer);
  saveCurrentProject();
  captureExcelFileIfChanged();

  try {
    if (!store.enginesReady) {
      store.addLog("Inicialitzant motors WASM per processar l'Excel...", "info");
      await initEngines();
    }
    const parsedData = await parseExcel(buffer);
    if (parsedData._sheet_info) {
      store.sheetInfo = parsedData._sheet_info;
      delete parsedData._sheet_info;
    }
    if (parsedData.editor_metadata) {
      store.editorMetadata = parsedData.editor_metadata;
      delete parsedData.editor_metadata;
    }
    if (parsedData._hierarchy_schema) {
      delete parsedData._hierarchy_schema;
    }

    store.excelJsonData = parsedData;
    saveCurrentProject();
    store.addLog("Dades de l'Excel interpretades correctament. Podeu consultar l'esquema.", "success");
  } catch (e) {
    store.addLog(`Error parsejant Excel: ${e.message}`, "error");
  }
};

// File handlers
const onExcelLoaded = async (file) => {
  if (store.excelJsonData) {
    pendingFile.value = file;
    showWarningModal.value = true;
  } else {
    await processExcelFile(file);
  }
};

// Llegeix el fitxer de plantilla pujat com a text i el registra a l'store
const onTemplateLoaded = async (file) => {
  const reader = new FileReader();
  reader.onload = (e) => {
    store.setTemplateFile(file, e.target.result);
  };
  reader.readAsText(file);
};

// Registra el document Word de referència pujat i el persisteix a IndexedDB per al document actiu
const onRefDocLoaded = async (file) => {
  store.setRefDocFile(file);
  const buffer = await file.arrayBuffer();
  const pName = currentProjectName.value || 'Default';
  const dName = activeDocName.value || 'Document Principal';
  
  // Store raw ArrayBuffer in IndexedDB for 100% persistent reload
  await saveBinaryFile(`${pName}:doc:${dName}:refDocBuffer`, buffer);
  captureRefDocIfChanged();
  store.addLog(`Document de referència '${file.name}' desat correctament per a '${dName}'.`, 'success');
};

// Demo Data Loader from workspace
const loadingDemo = ref(false);
const loadDemo = async () => {
  loadingDemo.value = true;
  store.addLog("Carregant fitxers de demostració des del directori local...", "info");
  
  try {
    // 1. Excel
    const excelRes = await fetch("plantilla_memoria_justificativa_PROVA.xlsx");
    if (!excelRes.ok) throw new Error("No s'ha trobat plantilla_memoria_justificativa_PROVA.xlsx al directori.");
    const excelBlob = await excelRes.blob();
    const excelFile = new File([excelBlob], "plantilla_memoria_justificativa_PROVA.xlsx", { type: "application/vnd.openxmlformats-officedocument.spreadsheetml.sheet" });
    await onExcelLoaded(excelFile);

    // 2. Template
    const tplRes = await fetch("memoria_justificativa.md.j2");
    if (!tplRes.ok) throw new Error("No s'ha trobat memoria_justificativa.md.j2 al directori.");
    const tplBlob = await tplRes.blob();
    const tplFile = new File([tplBlob], "memoria_justificativa.md.j2", { type: "text/plain" });
    await onTemplateLoaded(tplFile);

    // 3. Reference DOCX
    const docxRes = await fetch("corporatiu-reference.docx");
    if (docxRes.ok) {
      const docxBlob = await docxRes.blob();
      const docxFile = new File([docxBlob], "corporatiu-reference.docx", { type: "application/vnd.openxmlformats-officedocument.wordprocessingml.document" });
      onRefDocLoaded(docxFile);
    }
    
    store.addLog("Tots els fitxers de demostració s'han carregat correctament.", "success");
  } catch (e) {
    store.addLog(`Error carregant demo: ${e.message}`, "error");
  } finally {
    loadingDemo.value = false;
  }
};

// Document Generation Pipeline
const dlJsonUrl = ref('');
const dlMdUrl = ref('');
const dlDocxUrl = ref('');

const latestLog = computed(() => {
  if (store.logs && store.logs.length > 0) {
    return store.logs[store.logs.length - 1];
  }
  return null;
});

const isGenerateReady = computed(() => {
  return (store.excelFile || store.excelJsonData) && store.templateText.trim().length > 0 && store.enginesReady;
});

const errorCopied = ref(false);
// Formata l'últim error de conversió Jinja2 en text llegible i el copia al porta-retalls per facilitar el suport/depuració
const copyErrorToClipboard = async () => {
  if (!store.lastConversionError) return;
  const err = store.lastConversionError;
  const textToCopy = `[ERROR CONVERSIÓ JINJA2 - ELIPS]\nTítol: ${err.title}\nMissatge: ${err.message}\nLínia afectada: ${err.line || 'N/A'}\n\nTraceback Tècnic:\n${err.traceback}`;
  try {
    await navigator.clipboard.writeText(textToCopy);
    errorCopied.value = true;
    setTimeout(() => {
      errorCopied.value = false;
    }, 2500);
  } catch (e) {
    console.error("Error en copiar al portaretalls:", e);
  }
};

// Orquestra el pipeline complet de generació: renderitza la plantilla Jinja2, compila el DOCX via Pandoc i prepara els enllaços de descàrrega
const generateDocuments = async () => {
  store.generating = true;
  store.clearLogs();
  store.clearConversionError();
  store.addLog("Iniciant pipeline de generació automatitzada de contractes públics...", "info");
  
  try {
    // 1. Jinja2 Compile
    store.addLog("Processant codi Jinja2 en dues passades...", "info");
    const resPayload = await renderMarkdown(store.templateText);
    let payload = null;
    if (typeof resPayload === 'string') {
      try {
        payload = JSON.parse(resPayload);
      } catch (_) {
        payload = { success: true, markdown: resPayload, htmlMarkdown: resPayload, issues: [] };
      }
    } else {
      payload = resPayload || {};
    }

    if (payload.success === false) {
      const errMsg = payload.error || payload.message || "Error desconegut en la conversió de Jinja2";
      store.addLog(`Error de conversió Jinja2: ${errMsg}`, "error");
      store.setConversionError({
        title: "Error de renderitzat / conversió Jinja2",
        message: payload.message || errMsg,
        traceback: payload.traceback || errMsg,
        line: payload.line || null
      });
      return;
    }

    store.renderedMarkdown = payload.htmlMarkdown || payload.markdown;
    store.cleanMarkdown = payload.markdown;
    store.issues = payload.issues || [];
    
    if (store.issues.length > 0) {
      store.addLog(`S'han detectat ${store.issues.length} incidències de variables no definides.`, "warning");
    } else {
      store.addLog("La plantilla s'ha renderitzat completament sense errors de claus buides.", "success");
    }

    // 2. Compile DOCX via Pandoc (utilitzant el markdown net sense enllaços intern HTML)
    store.addLog("Preparant document Word...", "info");
    let refBuf = null;
    if (store.refDocFile) {
      refBuf = await store.refDocFile.arrayBuffer();
    } else if (store.config.useDefaultRef) {
      store.addLog("Descarregant corporatiu-reference.docx per defecte...", "info");
      try {
        const res = await fetch("corporatiu-reference.docx");
        if (res.ok) refBuf = await res.arrayBuffer();
      } catch (_) {}
    }
    
    const docxBlob = await compileDocx(store.cleanMarkdown || store.renderedMarkdown, refBuf, {});
    
    // Create Download Blobs
    if (dlDocxUrl.value) URL.revokeObjectURL(dlDocxUrl.value);
    if (dlMdUrl.value) URL.revokeObjectURL(dlMdUrl.value);
    if (dlJsonUrl.value) URL.revokeObjectURL(dlJsonUrl.value);
    
    dlDocxUrl.value = URL.createObjectURL(docxBlob);
    
    const mdBlob = new Blob([store.cleanMarkdown || store.renderedMarkdown], { type: 'text/markdown' });
    dlMdUrl.value = URL.createObjectURL(mdBlob);
    
    const jsonBlob = new Blob([JSON.stringify(store.excelJsonData, null, 2)], { type: 'application/json' });
    dlJsonUrl.value = URL.createObjectURL(jsonBlob);
    
    store.addLog("Tots els fitxers transpilats correctament. Baixeu-los al panell lateral.", "success");
    store.activeTab = 'preview';
    
  } catch (e) {
    const errText = e.message || String(e);
    store.addLog(`El procés ha fallat catastròficament: ${errText}`, "error");
    store.setConversionError({
      title: "Fallada en la generació del document",
      message: errText,
      traceback: e.stack || errText,
      line: null
    });
  } finally {
    store.generating = false;
  }
};
</script>

<template>
  <div class="app-viewport">
    <!-- Loading Screen Overlay -->
    <div v-if="isLoading" class="loading-screen">
      <div class="loading-card">
        <div class="loading-logo">elips</div>
        <h2 class="loading-title">elips — Editor de LIcitacions PúbliqueS</h2>
        <p class="loading-subtitle">S'estan carregant Pyodide, Pandoc i l'entorn de compilació regional en local...</p>
        
        <div class="loading-spinner-container">
          <div class="loading-spinner"></div>
          <div class="loading-spinner-inner"></div>
        </div>
        
        <div class="loading-status-box" v-if="latestLog">
          <span class="status-dot"></span>
          <span class="status-text">{{ latestLog.text }}</span>
        </div>
      </div>
    </div>

    <!-- Main Workspace UI (hidden during loading) -->
    <div v-else class="app-main-layout">
      <!-- Standard Header (hidden in Maximized Mode) -->
      <header v-show="!store.isMaximized">
        <div class="brand">
          <div class="brand-logo" title="elips: Editor de LIcitacions PúbliqueS">elips</div>
          <div class="brand-title">
            <h1>elips</h1>
            <p>Editor de LIcitacions PúbliqueS</p>
          </div>
        </div>
        
        <div style="display: flex; align-items: center; gap: 8px; background: rgba(255,255,255,0.06); padding: 4px 10px; border-radius: 16px; border: 1px solid var(--border-color); margin-left: auto; margin-right: 16px;">
          <span style="font-size: 0.7rem; color: var(--text-muted); font-weight: 700; letter-spacing: 0.5px; text-transform: uppercase;">PROJECTE:</span>
          <span style="font-size: 0.82rem; color: var(--text-primary); font-weight: 700; font-family: monospace; max-width: 140px; overflow: hidden; text-overflow: ellipsis; white-space: nowrap;" :title="currentProjectName">
            {{ currentProjectName }}
          </span>
          <button class="btn btn-secondary" style="padding: 3px 8px; font-size: 0.72rem; width: auto; height: 26px; font-weight: 500; display: inline-flex; align-items: center; gap: 4px;" @click="openProjectsModal" title="📂 Gestiona els projectes locals de dades">
            <svg xmlns="http://www.w3.org/2000/svg" width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M22 19a2 2 0 0 1-2 2H4a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h5l2 3h9a2 2 0 0 1 2 2z"/></svg>
            <span v-if="store.config.showButtonTexts">Gestiona</span>
          </button>
          <button class="btn btn-secondary" style="padding: 3px 8px; font-size: 0.72rem; width: auto; height: 26px; font-weight: 500; display: inline-flex; align-items: center; gap: 4px;" @click="loadDemo" :disabled="loadingDemo" title="✨ Carrega dades de demostració per provar l'aplicació">
            <svg xmlns="http://www.w3.org/2000/svg" width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="m12 3-1.912 5.813a2 2 0 0 1-1.275 1.275L3 12l5.813 1.912a2 2 0 0 1 1.275 1.275L12 21l1.912-5.813a2 2 0 0 1 1.275-1.275L21 12l-5.813-1.912a2 2 0 0 1-1.275-1.275L12 3z"/></svg>
            <span v-if="store.config.showButtonTexts">Demo</span>
          </button>
          <button class="btn btn-primary" style="padding: 3px 8px; font-size: 0.72rem; width: auto; height: 26px; display: inline-flex; align-items: center; gap: 4px; font-weight: 600;" @click="downloadAllProjectFiles" title="📥 Descarrega tots els fitxers originals del projecte actiu">
            <svg xmlns="http://www.w3.org/2000/svg" width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"/><polyline points="7 10 12 15 17 10"/><line x1="12" y1="15" x2="12" y2="3"/></svg>
            <span v-if="store.config.showButtonTexts">Desar fitxers</span>
          </button>
          <button class="btn btn-secondary" style="padding: 3px 8px; font-size: 0.72rem; width: auto; height: 26px; font-weight: 500; display: inline-flex; align-items: center; gap: 4px;" @click="isHistoryModalOpen = true" title="📜 Navegador d'Històric de versions, diferencials i punts de control">
            <svg xmlns="http://www.w3.org/2000/svg" width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" style="color: var(--color-primary);"><circle cx="12" cy="12" r="10"/><polyline points="12 6 12 12 16 14"/></svg>
            <span v-if="store.config.showButtonTexts">Històric</span>
          </button>
          <button class="btn btn-secondary" style="padding: 3px 8px; font-size: 0.72rem; width: auto; height: 26px; font-weight: 500; display: inline-flex; align-items: center; gap: 4px;" @click="isCollabPanelOpen = true" :title="collabActivityTitle">
            <svg xmlns="http://www.w3.org/2000/svg" width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" :style="{ color: isCollabActive ? 'var(--color-success, #16a34a)' : 'currentColor' }"><path d="M17 21v-2a4 4 0 0 0-4-4H5a4 4 0 0 0-4 4v2"/><circle cx="9" cy="7" r="4"/><path d="M23 21v-2a4 4 0 0 0-3-3.87"/><path d="M16 3.13a4 4 0 0 1 0 7.75"/></svg>
            <span v-if="store.config.showButtonTexts">Col·laboració</span>
          </button>
        </div>

        <div class="header-actions">
          <!-- Universal Maximize / Restore Toggle Button (Icon only) -->
          <button 
            class="btn-icon-only" 
            @click="store.toggleMaximize" 
            :title="store.isMaximized ? 'Restaura la mida de la finestra' : 'Maximitza la finestra'"
            style="width: 32px; height: 32px;"
          >
            <svg v-if="!store.isMaximized" xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect width="18" height="18" x="3" y="3" rx="2"/></svg>
            <svg v-else xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect width="14" height="14" x="8" y="8" rx="2"/><path d="M4 16V6a2 2 0 0 1 2-2h10"/></svg>
          </button>

          <!-- Terminal Logs Drawer Toggle -->
          <button class="btn-icon-only" :class="{ 'btn-active': isTerminalOpen }" @click="isTerminalOpen = !isTerminalOpen" title="Mostra la terminal de logs i incidències" style="position: relative; width: 32px; height: 32px;">
            <svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-terminal"><polyline points="4 17 10 11 4 5"/><line x1="12" x2="20" y1="19" y2="19"/></svg>
            <span v-if="store.issues.length > 0" class="badge-dot"></span>
          </button>

          <!-- Theme Toggle -->
          <button class="btn-icon-only" @click="toggleTheme" title="Canvia el tema (Clar/Fosc)" style="width: 32px; height: 32px;">
            <svg v-if="!isThemeDark" xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-sun"><circle cx="12" cy="12" r="4"/><path d="M12 2v2"/><path d="M12 20v2"/><path d="m4.93 4.93 1.41 1.41"/><path d="m17.66 17.66 1.41 1.41"/><path d="M2 12h2"/><path d="M20 12h2"/><path d="m6.34 17.66-1.41 1.41"/><path d="m19.07 4.93-1.41 1.41"/></svg>
            <svg v-else xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-moon"><path d="M12 3a6 6 0 0 0 9 9 9 0 1 1-9-9Z"/></svg>
          </button>
          
          <!-- Settings toggle -->
          <button class="btn-icon-only" @click="isSettingsOpen = true" title="Configuració avançada" style="width: 32px; height: 32px;">
            <svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-settings"><path d="M12.22 2h-.44a2 2 0 0 0-2 2v.18a2 2 0 0 1-1 1.73l-.43.25a2 2 0 0 1-2 0l-.15-.08a2 2 0 0 0-2.73.73l-.22.38a2 2 0 0 0 .73 2.73l.15.1a2 2 0 0 1 1 1.72v.51a2 2 0 0 1-1 1.74l-.15.09a2 2 0 0 0-.73 2.73l.22.38a2 2 0 0 0 2.73.73l.15-.08a2 2 0 0 1 2 0l.43.25a2 2 0 0 1 1 1.73V20a2 2 0 0 0 2 2h.44a2 2 0 0 0 2-2v-.18a2 2 0 0 1 1-1.73l.43-.25a2 2 0 0 1 2 0l.15.08a2 2 0 0 0 2.73-.73l.22-.39a2 2 0 0 0-.73-2.73l-.15-.08a2 2 0 0 1-1-1.74v-.5a2 2 0 0 1 1-1.74l.15-.1a2 2 0 0 1 1-1.73V4a2 2 0 0 0-2-2z"/><circle cx="12" cy="12" r="3"/></svg>
          </button>
        </div>
      </header>

    <!-- Microsoft Office Ribbon Part 1: Tab Selector & Quick Action Bar -->
    <div v-show="!store.isMaximized" class="office-tab-bar" style="display: flex; align-items: center; justify-content: space-between; background: var(--bg-secondary); border-bottom: 1px solid var(--border-color); padding: 0 1rem; flex-shrink: 0; min-height: 38px;">
      <!-- Office Tabs (Left) -->
      <div class="office-tabs" style="display: flex; align-items: stretch; gap: 4px; margin-bottom: -1px;">
        <button 
          class="office-tab-btn" 
          :class="{ active: store.activeTab === 'upload' }" 
          @click="store.setActiveTab('upload')"
          title="📁 Carregar fitxers Excel, Plantilles i Document de referència"
        >
          <svg xmlns="http://www.w3.org/2000/svg" width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M14.5 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V7.5L14.5 2z"/><polyline points="14 2 14 8 20 8"/></svg>
          <span>Fitxers</span>
        </button>
        <button 
          class="office-tab-btn" 
          :class="{ active: store.activeTab === 'data' }" 
          @click="store.setActiveTab('data')"
          title="📊 Inspector i editor de dades Excel"
        >
          <svg xmlns="http://www.w3.org/2000/svg" width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M3 3h18v18H3z"/><path d="M3 9h18M3 15h18M9 3v18M15 3v18"/></svg>
          <span>Dades</span>
        </button>
        <button 
          class="office-tab-btn" 
          :class="{ active: store.activeTab === 'template' }" 
          @click="store.setActiveTab('template')"
          title="📝 Editor de la plantilla Jinja2"
        >
          <svg xmlns="http://www.w3.org/2000/svg" width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z"/><polyline points="14 2 14 8 20 8"/><line x1="16" y1="13" x2="8" y2="13"/><line x1="16" y1="17" x2="8" y2="17"/></svg>
          <span>Plantilla</span>
        </button>
        <button 
          class="office-tab-btn" 
          :class="{ active: store.activeTab === 'preview' }" 
          @click="store.setActiveTab('preview')"
          title="👁️ Previsualització del document i compilació"
        >
          <svg xmlns="http://www.w3.org/2000/svg" width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M1 12s4-8 11-8 11 8 11 8-4 8-11 8-11-8-11-8z"/><circle cx="12" cy="12" r="3"/></svg>
          <span>Previsualització</span>
        </button>
      </div>

      <!-- Right Side: Document Toolbar -->
      <div style="display: flex; align-items: center; gap: 8px; padding: 2px 0;">
        <span style="font-size: 0.72rem; color: var(--text-muted); font-weight: 700; text-transform: uppercase;">Doc:</span>
        <select 
          :value="activeDocName" 
          @change="switchActiveDocument($event.target.value)" 
          class="data-input" 
          style="width: 170px; height: 26px; font-size: 0.8rem; font-weight: bold; padding: 1px 6px;"
          title="Selecciona el document de treball actiu"
        >
          <option v-for="dName in documentsList" :key="dName" :value="dName">
            {{ dName }}
          </option>
        </select>
        
        <button class="btn btn-secondary" style="padding: 2px 7px; font-size: 0.72rem; height: 26px; font-weight: 500; display: inline-flex; align-items: center; gap: 4px;" @click="createNewDocument" title="➕ Crea un nou document en aquest projecte">
          <svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><line x1="12" y1="5" x2="12" y2="19"/><line x1="5" y1="12" x2="19" y2="12"/></svg>
          <span v-if="store.config.showButtonTexts">Nou</span>
        </button>
        <button 
          v-if="activeDocName !== 'Document Principal'"
          class="btn btn-secondary text-danger" 
          style="padding: 2px 7px; font-size: 0.72rem; height: 26px; border-color: rgba(239, 68, 68, 0.2); background: transparent; display: inline-flex; align-items: center; gap: 4px;" 
          @click="deleteDocument(activeDocName)"
          title="🗑️ Elimina el document actual"
        >
          <svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><polyline points="3 6 5 6 21 6"/><path d="M19 6v14a2 2 0 0 1-2 2H7a2 2 0 0 1-2-2V6m3 0V4a2 2 0 0 1 2-2h4a2 2 0 0 1 2 2v2"/></svg>
          <span v-if="store.config.showButtonTexts">Elimina</span>
        </button>

        <button 
          class="btn btn-primary" 
          :style="saveStatus === 'modified' ? 'padding: 2px 9px; font-size: 0.72rem; height: 26px; font-weight: 700; background: #d97706; color: white; border: none; display: inline-flex; align-items: center; gap: 4px;' : 'padding: 2px 9px; font-size: 0.72rem; height: 26px; font-weight: 600; border: none; background: var(--color-primary); display: inline-flex; align-items: center; gap: 4px;'" 
          @click="manualSave" 
          title="💾 Desa manualment el document i projecte actuals (Ctrl+S)"
        >
          <svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M19 21H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h11l5 5v11a2 2 0 0 1-2 2z"/><polyline points="17 21 17 13 7 13 7 21"/><polyline points="7 3 7 8 15 8"/></svg>
          <span v-if="store.config.showButtonTexts">Desa</span>
        </button>

        <span 
          v-if="saveStatus === 'saved'" 
          style="display: inline-flex; align-items: center; font-size: 0.7rem; font-weight: 600; color: var(--color-success); background: var(--color-success-light); padding: 1px 6px; border-radius: 8px; border: 1px solid var(--color-success);" 
          title="Tots els canvis desats"
        >
          🟢
        </span>
        <span 
          v-else-if="saveStatus === 'modified'" 
          style="display: inline-flex; align-items: center; font-size: 0.7rem; font-weight: 600; color: #b45309; background: #fef3c7; padding: 1px 6px; border-radius: 8px; border: 1px solid #f59e0b;" 
          title="Modificat"
        >
          🟠
        </span>
        <span
          v-else-if="saveStatus === 'saving'"
          style="display: inline-flex; align-items: center; font-size: 0.7rem; font-weight: 600; color: var(--color-primary); background: var(--color-primary-light); padding: 1px 6px; border-radius: 8px; border: 1px solid var(--color-primary);"
          class="loading-pulse"
          title="Desant..."
        >
          🔵
        </span>
        <span
          v-else-if="saveStatus === 'error'"
          style="display: inline-flex; align-items: center; font-size: 0.7rem; font-weight: 700; color: white; background: var(--color-danger); padding: 1px 6px; border-radius: 8px; border: 1px solid var(--color-danger); cursor: help;"
          title="Error en desar -- els últims canvis NO s'han pogut desar. Vegeu el registre d'activitat per als detalls."
        >
          🔴
        </span>
      </div>
    </div>

    <!-- Microsoft Office Ribbon Part 2: Tool Content Groups (Organized in Columns with max 2 rows) -->
    <div v-show="!store.isMaximized" class="office-tools-bar" style="display: flex; align-items: stretch; background: var(--bg-tertiary); border-bottom: 1px solid var(--border-color); padding: 4px 1rem; flex-shrink: 0; min-height: 64px; overflow-x: auto; gap: 12px;">

      <!-- TOOLS FOR DADES TAB -->
      <template v-if="store.activeTab === 'data'">
        <!-- Group: Vista -->
        <div class="ribbon-group-card">
          <div class="ribbon-group-body" style="display: grid; grid-template-rows: repeat(2, 28px); grid-auto-flow: column; gap: 4px;">
            <div class="segmented-control" style="display: inline-flex; border: 1px solid var(--border-color); border-radius: 4px; padding: 1px; background: var(--bg-primary); grid-row: 1;">
              <button 
                class="btn-segment" 
                :class="{ active: store.dataActions?.getViewMode && store.dataActions.getViewMode() === 'complete' }"
                @click="store.dataActions?.setViewMode && store.dataActions.setViewMode('complete')"
                style="padding: 2px 6px; font-size: 0.72rem; border: none; background: transparent; cursor: pointer; border-radius: 3px; color: var(--text-primary); display: inline-flex; align-items: center; gap: 4px;"
                title="📋 Mode Complet: Mostra tots els fulls de dades desglossats"
              >
                <svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect x="3" y="3" width="7" height="7"/><rect x="14" y="3" width="7" height="7"/><rect x="14" y="14" width="7" height="7"/><rect x="3" y="14" width="7" height="7"/></svg>
                <span v-if="store.config.showButtonTexts">Complet</span>
              </button>
              <button 
                class="btn-segment" 
                :class="{ active: store.dataActions?.getViewMode && store.dataActions.getViewMode() === 'compact' }"
                @click="store.dataActions?.setViewMode && store.dataActions.setViewMode('compact')"
                style="padding: 2px 6px; font-size: 0.72rem; border: none; background: transparent; cursor: pointer; border-radius: 3px; color: var(--text-primary); display: inline-flex; align-items: center; gap: 4px;"
                title="🔍 Mode Compacte: Mostra el full seleccionat en mode de fitxa compacta"
              >
                <svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><line x1="8" y1="6" x2="21" y2="6"/><line x1="8" y1="12" x2="21" y2="12"/><line x1="8" y1="18" x2="21" y2="18"/><line x1="3" y1="6" x2="3.01" y2="6"/><line x1="3" y1="12" x2="3.01" y2="12"/><line x1="3" y1="18" x2="3.01" y2="18"/></svg>
                <span v-if="store.config.showButtonTexts">Compacte</span>
              </button>
            </div>
            <button 
              class="btn btn-secondary" 
              style="padding: 2px 8px; font-size: 0.72rem; height: 28px; grid-row: 2; display: inline-flex; align-items: center; gap: 4px;"
              @click="store.dataActions?.toggleJsonView && store.dataActions.toggleJsonView()"
              title="📄 Commuta entre la vista estructurada per fulls i la vista del JSON natiu"
            >
              <svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><polyline points="16 18 22 12 16 6"/><polyline points="8 6 2 12 8 18"/></svg>
              <span v-if="store.config.showButtonTexts">{{ store.dataActions?.getShowJsonView && store.dataActions.getShowJsonView() ? 'Fulls' : 'Mostra JSON' }}</span>
            </button>
          </div>
          <div class="ribbon-group-label">VISTA</div>
        </div>

        <!-- Group: Conjunt de Dades Actiu (Mode Compacte) -->
        <div v-if="store.dataActions?.getViewMode && store.dataActions.getViewMode() === 'compact'" class="ribbon-group-card">
          <div class="ribbon-group-body" style="display: flex; align-items: center; justify-content: center; height: 100%; min-width: 170px;">
            <select 
              :value="store.dataActions?.getSelectedCompactSheet && store.dataActions.getSelectedCompactSheet()"
              @change="store.dataActions?.setSelectedCompactSheet && store.dataActions.setSelectedCompactSheet($event.target.value)"
              class="data-input" 
              style="height: 28px; font-size: 0.75rem; padding: 2px 6px; width: 100%; border-color: var(--border-color); background: var(--bg-primary); color: var(--text-primary); border-radius: 4px;"
              title="Selecciona el conjunt de dades actiu per editar en mode compacte"
            >
              <option 
                v-for="sheetName in (store.dataActions?.getRootSheetNames ? store.dataActions.getRootSheetNames() : [])" 
                :key="sheetName" 
                :value="sheetName"
              >
                {{ sheetName }}
              </option>
            </select>
          </div>
          <div class="ribbon-group-label">CONJUNT ACTIU</div>
        </div>

        <!-- Group: Estructura (Nou Full, Configura Tipus i Restaura de l'Excel) -->
        <div class="ribbon-group-card">
          <div class="ribbon-group-body" style="display: grid; grid-template-rows: repeat(2, 28px); grid-auto-flow: column; gap: 4px;">
            <button 
              class="btn btn-secondary" 
              style="padding: 2px 8px; font-size: 0.72rem; height: 28px; grid-row: 1; display: inline-flex; align-items: center; gap: 4px;"
              @click="store.dataActions?.openNewSheetModal && store.dataActions.openNewSheetModal()"
              title="Crea un nou full o conjunt de dades des de l'aplicació"
            >
              <svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><line x1="12" y1="5" x2="12" y2="19"/><line x1="5" y1="12" x2="19" y2="12"/></svg>
              <span v-if="store.config.showButtonTexts">Nou Conjunt</span>
            </button>

            <button 
              class="btn btn-secondary" 
              style="padding: 2px 8px; font-size: 0.72rem; height: 28px; grid-row: 2; display: inline-flex; align-items: center; gap: 4px;"
              @click="store.dataActions?.openGroupConfigActive && store.dataActions.openGroupConfigActive()"
              title="Configura tipus de dades i format del conjunt actual"
            >
              <svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M12.22 2h-.44a2 2 0 0 0-2 2v.18a2 2 0 0 1-1 1.73l-.43.25a2 2 0 0 1-2 0l-.15-.08a2 2 0 0 0-2.73.73l-.22.38a2 2 0 0 0 .73 2.73l.15.1a2 2 0 0 1 1 1.72v.51a2 2 0 0 1-1 1.74l-.15.09a2 2 0 0 0-.73 2.73l.22.38a2 2 0 0 0 2.73.73l.15-.08a2 2 0 0 1 2 0l.43.25a2 2 0 0 1 1 1.73V20a2 2 0 0 0 2 2h.44a2 2 0 0 0 2-2v-.18a2 2 0 0 1 1-1.73l.43-.25a2 2 0 0 1 2 0l.15.08a2 2 0 0 0 2.73-.73l.22-.39a2 2 0 0 0-.73-2.73l-.15-.08a2 2 0 0 1-1-1.74v-.5a2 2 0 0 1 1-1.74l.15-.1a2 2 0 0 1 1-1.73V4a2 2 0 0 0-2-2z"/><circle cx="12" cy="12" r="3"/></svg>
              <span v-if="store.config.showButtonTexts">Configura Tipus</span>
            </button>

            <button 
              class="btn btn-secondary" 
              style="padding: 2px 8px; font-size: 0.72rem; height: 100%; grid-row: 1 / span 2; display: inline-flex; align-items: center; gap: 4px; border: 1px solid var(--border-color);"
              @click="restoreConfigFromExcel"
              title="Restaura la configuració del model de dades (tipus de camps, fórmules, metadades) directament des del full de càlcul Excel original"
            >
              <svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"/><polyline points="7 10 12 15 17 10"/><line x1="12" y1="15" x2="12" y2="3"/></svg>
              <span v-if="store.config.showButtonTexts">Restaura de l'Excel</span>
            </button>
          </div>
          <div class="ribbon-group-label">ESTRUCTURA</div>
        </div>

        <!-- Group: Portaretalls de Configuració -->
        <div class="ribbon-group-card">
          <div class="ribbon-group-body" style="display: grid; grid-template-rows: repeat(2, 28px); grid-auto-flow: column; gap: 4px;">
            <button 
              class="btn btn-secondary" 
              style="padding: 2px 8px; font-size: 0.72rem; height: 28px; grid-row: 1; display: inline-flex; align-items: center; gap: 4px;"
              @click="store.dataActions?.copyGlobalConfig && store.dataActions.copyGlobalConfig()"
              title="Copia la configuració de TOTS els conjunts de dades al portaretalls"
            >
              <svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect x="9" y="9" width="13" height="13" rx="2" ry="2"/><path d="M5 15H4a2 2 0 0 1-2-2V4a2 2 0 0 1 2-2h9a2 2 0 0 1 2 2v1"/></svg>
              <span v-if="store.config.showButtonTexts">Copia Config</span>
            </button>

            <button 
              class="btn btn-secondary" 
              style="padding: 2px 8px; font-size: 0.72rem; height: 28px; grid-row: 2; display: inline-flex; align-items: center; gap: 4px;"
              @click="store.dataActions?.pasteGlobalConfig && store.dataActions.pasteGlobalConfig()"
              title="Enganxa la configuració global de dades des del portaretalls"
            >
              <svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M16 4h2a2 2 0 0 1 2 2v14a2 2 0 0 1-2 2H6a2 2 0 0 1-2-2V6a2 2 0 0 1 2-2h2"/><rect x="8" y="2" width="8" height="4" rx="1" ry="1"/></svg>
              <span v-if="store.config.showButtonTexts">Enganxa Config</span>
            </button>
          </div>
          <div class="ribbon-group-label">PORTARETALLS</div>
        </div>

        <!-- Group: Dades -->
        <div class="ribbon-group-card">
          <div class="ribbon-group-body" style="display: grid; grid-template-rows: repeat(2, 28px); grid-auto-flow: column; gap: 4px;">
            <button 
              class="btn btn-secondary" 
              style="padding: 2px 8px; font-size: 0.72rem; height: 28px; grid-row: 1; display: inline-flex; align-items: center; gap: 4px;"
              @click="store.dataActions?.loadMockData && store.dataActions.loadMockData()"
              title="Carrega dades de prova en l'esquema jeràrquic"
            >
              <svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M10 2v7.527a2 2 0 0 1-.211.896L4.72 20.55a1 1 0 0 0 .9 1.45h12.76a1 1 0 0 0 .9-1.45l-5.069-10.127A2 2 0 0 1 14 9.527V2"/><line x1="8.5" y1="2" x2="15.5" y2="2"/></svg>
              <span v-if="store.config.showButtonTexts">Dades de Prova</span>
            </button>
            <button 
              class="btn btn-secondary" 
              style="padding: 2px 10px; font-size: 0.72rem; height: 28px; grid-row: 2; display: inline-flex; align-items: center; gap: 4px;"
              :disabled="store.dataActions?.savingExcel && store.dataActions.savingExcel()"
              @click="store.dataActions?.exportExcel && store.dataActions.exportExcel()"
              title="Exporta les dades de tornada a un fitxer d'Excel (.xlsx)"
            >
              <svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"/><polyline points="7 10 12 15 17 10"/><line x1="12" y1="15" x2="12" y2="3"/></svg>
              <span v-if="store.config.showButtonTexts">{{ store.dataActions?.savingExcel && store.dataActions.savingExcel() ? 'Guardant...' : 'Baixa Excel' }}</span>
            </button>

            <!-- Checkbox Depuració Càlculs -->
            <label 
              style="display: inline-flex; align-items: center; gap: 5px; font-size: 0.72rem; font-weight: 600; cursor: pointer; color: var(--text-primary); padding: 0 8px; grid-row: 1 / span 2; height: 100%; border: 1px solid var(--border-color); border-radius: var(--radius-xs); background: var(--bg-primary); user-select: none;"
              title="Activa o desactiva els missatges detallats de depuració de càlculs al registre del terminal"
            >
              <input 
                type="checkbox" 
                v-model="store.debugComputedFields" 
                @change="localStorage.setItem('debugComputedFields', String(store.debugComputedFields))"
                style="cursor: pointer;"
              />
              <span v-if="store.config.showButtonTexts">Depura Càlculs</span>
            </label>
          </div>
          <div class="ribbon-group-label">DADES</div>
        </div>
      </template>

      <!-- TOOLS FOR PLANTILLA TAB -->
      <template v-else-if="store.activeTab === 'template'">
        <!-- Group: Visualització -->
        <div class="ribbon-group-card">
          <div class="ribbon-group-body" style="display: grid; grid-template-rows: repeat(2, 28px); grid-auto-flow: column; gap: 4px;">
            <button
              class="btn"
              :class="(store.editorActions?.getActiveTab && store.editorActions.getActiveTab() === 'visual') ? 'btn-primary' : 'btn-secondary'"
              style="padding: 2px 8px; font-size: 0.72rem; height: 28px; grid-row: 1; display: inline-flex; align-items: center; gap: 4px;"
              @click="store.editorActions?.switchEditorTab && store.editorActions.switchEditorTab('visual')"
              title="👁️ Editor Visual (WYSIWYG)"
            >
              <svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M2 12s3-7 10-7 10 7 10 7-3 7-10 7-10-7-10-7Z"/><circle cx="12" cy="12" r="3"/></svg>
              <span v-if="store.config.showButtonTexts">Visual</span>
            </button>
            <button
              class="btn"
              :class="(store.editorActions?.getActiveTab && store.editorActions.getActiveTab() === 'code') ? 'btn-primary' : 'btn-secondary'"
              style="padding: 2px 8px; font-size: 0.72rem; height: 28px; grid-row: 2; display: inline-flex; align-items: center; gap: 4px;"
              @click="store.editorActions?.switchEditorTab && store.editorActions.switchEditorTab('code')"
              title="📄 Codi Markdown + Jinja2"
            >
              <svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><polyline points="16 18 22 12 16 6"/><polyline points="8 6 2 12 8 18"/></svg>
              <span v-if="store.config.showButtonTexts">Codi</span>
            </button>
          </div>
          <div class="ribbon-group-label">VISUALITZACIÓ</div>
        </div>

        <!-- Group: Metadades -->
        <div class="ribbon-group-card">
          <div class="ribbon-group-body" style="display: flex; align-items: center; height: 60px;">
            <button 
              class="btn btn-secondary" 
              style="padding: 4px 10px; font-size: 0.75rem; height: 48px; display: flex; flex-direction: column; align-items: center; justify-content: center; gap: 2px;"
              @click="store.editorActions?.openMetadataModal && store.editorActions.openMetadataModal()"
              title="🏷️ Metadades Pandoc (Títol, autor, data, índex...)"
            >
              <svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M20.59 13.41l-7.17 7.17a2 2 0 0 1-2.83 0L2 12V2h10l8.59 8.59a2 2 0 0 1 0 2.82z"/><line x1="7" y1="7" x2="7.01" y2="7"/></svg>
              <span v-if="store.config.showButtonTexts" style="font-size: 0.72rem;">Metadades</span>
            </button>
          </div>
          <div class="ribbon-group-label">METADADES</div>
        </div>

        <!-- Group: Format -->
        <div class="ribbon-group-card">
          <div class="ribbon-group-body" style="display: grid; grid-template-rows: repeat(2, 28px); grid-auto-flow: column; gap: 4px;">
            <select 
              style="width: 110px; height: 28px; padding: 1px 4px; font-size: 0.75rem; grid-row: 1; grid-column: 1;" 
              @change="store.editorActions?.formatBlock && store.editorActions.formatBlock($event.target.value); $event.target.value = '';" 
              title="Format de paràgraf (Títols H1-H6 o Paràgraf)"
            >
              <option value="">Format...</option>
              <option value="H1">Títol 1 (#)</option>
              <option value="H2">Títol 2 (##)</option>
              <option value="H3">Títol 3 (###)</option>
              <option value="H4">Títol 4 (####)</option>
              <option value="H5">Títol 5 (#####)</option>
              <option value="H6">Títol 6 (######)</option>
              <option value="P">Paràgraf (p)</option>
            </select>
            <div style="display: flex; gap: 3px; grid-row: 2; grid-column: 1;">
              <button class="btn btn-secondary" style="padding: 2px 7px; font-size: 0.72rem; height: 28px; font-weight: bold; flex: 1;" @click="store.editorActions?.formatDoc && store.editorActions.formatDoc('bold')" title="Negreta (Ctrl+B)"><b>B</b></button>
              <button class="btn btn-secondary" style="padding: 2px 7px; font-size: 0.72rem; height: 28px; font-style: italic; flex: 1;" @click="store.editorActions?.formatDoc && store.editorActions.formatDoc('italic')" title="Cursiva (Ctrl+I)"><i>I</i></button>
              <button class="btn btn-secondary" style="padding: 2px 7px; font-size: 0.72rem; height: 28px; flex: 1;" @click="store.editorActions?.insertList && store.editorActions.insertList('unordered')" title="Llista de punts">•</button>
              <button class="btn btn-secondary" style="padding: 2px 7px; font-size: 0.72rem; height: 28px; flex: 1;" @click="store.editorActions?.insertList && store.editorActions.insertList('ordered')" title="Llista numerada">1.</button>
            </div>
          </div>
          <div class="ribbon-group-label">FORMAT</div>
        </div>

        <!-- Group: Desfer/Refer -->
        <div class="ribbon-group-card">
          <div class="ribbon-group-body" style="display: flex; gap: 3px; height: 28px;">
            <button class="btn btn-secondary" style="padding: 2px 7px; font-size: 0.72rem; height: 28px; display: inline-flex; align-items: center; gap: 4px;" :disabled="!(store.editorActions?.canUndo && store.editorActions.canUndo())" @click="store.editorActions?.undo && store.editorActions.undo()" title="Desfer darrer canvi (Ctrl+Z)">
              <svg xmlns="http://www.w3.org/2000/svg" width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M3 7v6h6"/><path d="M21 17a9 9 0 0 0-9-9 9 9 0 0 0-6 2.3L3 13"/></svg>
              <span v-if="store.config.showButtonTexts">Desfés</span>
            </button>
            <button class="btn btn-secondary" style="padding: 2px 7px; font-size: 0.72rem; height: 28px; display: inline-flex; align-items: center; gap: 4px;" :disabled="!(store.editorActions?.canRedo && store.editorActions.canRedo())" @click="store.editorActions?.redo && store.editorActions.redo()" title="Refer canvi (Ctrl+Y)">
              <svg xmlns="http://www.w3.org/2000/svg" width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M21 7v6h-6"/><path d="M3 17a9 9 0 0 1 9-9 9 9 0 0 1 6 2.3l3 2.7"/></svg>
              <span v-if="store.config.showButtonTexts">Refés</span>
            </button>
          </div>
          <div class="ribbon-group-label">DESFER</div>
        </div>

        <!-- Group: Insereix -->
        <div class="ribbon-group-card">
          <div class="ribbon-group-body" style="display: grid; grid-template-rows: repeat(2, 28px); grid-auto-flow: column; gap: 4px;">
            <button class="btn btn-secondary" style="padding: 2px 8px; font-size: 0.72rem; height: 28px; grid-row: 1; display: inline-flex; align-items: center; gap: 4px;" @click="store.editorActions?.openTableModal && store.editorActions.openTableModal()" title="📊 Insereix taula automàtica des de l'Excel">
              <svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect width="18" height="18" x="3" y="3" rx="2"/><path d="M3 9h18M3 15h18M9 3v18"/></svg>
              <span v-if="store.config.showButtonTexts">Taula</span>
            </button>
            <button class="btn btn-secondary" style="padding: 2px 8px; font-size: 0.72rem; height: 28px; grid-row: 2; display: inline-flex; align-items: center; gap: 4px;" @click="store.editorActions?.openBlockModal && store.editorActions.openBlockModal('for_row')" title="🔁 Insereix bucle de fila per a taules manuals">
              <svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="m17 2 4 4-4 4"/><path d="M3 11v-1a4 4 0 0 1 4-4h14"/><path d="m7 22-4-4 4-4"/><path d="M21 13v1a4 4 0 0 1-4 4H3"/></svg>
              <span v-if="store.config.showButtonTexts">Bucle de Fila</span>
            </button>
            <button class="btn btn-secondary" style="padding: 2px 8px; font-size: 0.72rem; height: 28px; grid-row: 1; grid-column: 2; display: inline-flex; align-items: center; gap: 4px;" @click="store.editorActions?.openMathModal && store.editorActions.openMathModal()" title="∑ Insereix o edita fórmula d'equació LaTeX / KaTeX">
              <svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M18 4H6l6 8-6 8h12"/></svg>
              <span v-if="store.config.showButtonTexts">Equació</span>
            </button>
            <button class="btn btn-secondary" style="padding: 2px 8px; font-size: 0.72rem; height: 28px; grid-row: 2; grid-column: 2; display: inline-flex; align-items: center; gap: 4px;" @click="store.editorActions?.openSpecialCharModal && store.editorActions.openSpecialCharModal()" title="Ω Insereix caràcters especials (guió llarg, espai no separable, etc.)">
              <span style="font-weight: bold; font-size: 0.85rem; color: var(--color-primary);">Ω</span>
              <span v-if="store.config.showButtonTexts">Caràcters</span>
            </button>
          </div>
          <div class="ribbon-group-label">INSEREIX</div>
        </div>

        <!-- Group: Estructura -->
        <div class="ribbon-group-card">
          <div class="ribbon-group-body" style="display: grid; grid-template-rows: repeat(2, 28px); grid-auto-flow: column; gap: 4px;">
            <button class="btn btn-secondary" style="padding: 2px 8px; font-size: 0.72rem; height: 28px; grid-row: 1; display: inline-flex; align-items: center; gap: 4px;" @click="store.editorActions?.openBlockModal && store.editorActions.openBlockModal('if')" title="🔀 Insereix condicional IF">
              <svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><line x1="6" y1="3" x2="6" y2="15"/><circle cx="18" cy="6" r="3"/><circle cx="6" cy="18" r="3"/><path d="M18 9a9 9 0 0 1-9 9"/></svg>
              <span v-if="store.config.showButtonTexts">IF</span>
            </button>
            <button class="btn btn-secondary" style="padding: 2px 8px; font-size: 0.72rem; height: 28px; grid-row: 2; display: inline-flex; align-items: center; gap: 4px;" @click="store.editorActions?.openBlockModal && store.editorActions.openBlockModal('for')" title="🔁 Insereix bucle FOR de text">
              <svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M21 12a9 9 0 0 0-9-9 9.75 9.75 0 0 0-6.74 2.74L3 8"/><path d="M3 3v5h5"/><path d="M3 12a9 9 0 0 0 9 9 9.75 9.75 0 0 0 6.74-2.74L21 16"/><path d="M16 21h5v-5"/></svg>
              <span v-if="store.config.showButtonTexts">FOR</span>
            </button>
            <button class="btn btn-secondary" style="padding: 2px 8px; font-size: 0.72rem; height: 28px; grid-row: 1; display: inline-flex; align-items: center; gap: 4px;" @click="store.editorActions?.openBlockModal && store.editorActions.openBlockModal('macro')" title="Insereix un bloc MACRO reutilitzable">
              <svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><polyline points="16 18 22 12 16 6"/><polyline points="8 6 2 12 8 18"/></svg>
              <span v-if="store.config.showButtonTexts">MACRO</span>
            </button>
            <button class="btn btn-secondary" style="padding: 2px 8px; font-size: 0.72rem; height: 28px; grid-row: 2; display: inline-flex; align-items: center; gap: 4px;" @click="store.editorActions?.openBlockModal && store.editorActions.openBlockModal('set')" title="Insereix un bloc SET (captura contingut en una variable)">
              <svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><line x1="5" y1="9" x2="19" y2="9"/><line x1="5" y1="15" x2="19" y2="15"/></svg>
              <span v-if="store.config.showButtonTexts">SET</span>
            </button>
          </div>
          <div class="ribbon-group-label">ESTRUCTURA</div>
        </div>

        <!-- Group: Verificació de Plantilla -->
        <div class="ribbon-group-card">
          <div class="ribbon-group-body" style="display: flex; align-items: center; gap: 6px; height: 60px;">
            <button 
              class="btn btn-secondary" 
              style="padding: 4px 10px; font-size: 0.72rem; height: 48px; display: flex; flex-direction: column; align-items: center; justify-content: center; gap: 2px; border-color: var(--color-primary); color: var(--color-primary); font-weight: 700;"
              @click="store.editorActions?.checkTemplateVariables && store.editorActions.checkTemplateVariables()"
              title="🔍 Executa la verificació sota demanda de totes les variables i bucles de la plantilla"
            >
              <svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><circle cx="11" cy="11" r="8"/><line x1="21" y1="21" x2="16.65" y2="16.65"/></svg>
              <span v-if="store.config.showButtonTexts">Comprova Plantilla</span>
            </button>
          </div>
          <div class="ribbon-group-label">VERIFICACIÓ</div>
        </div>
      </template>

      <!-- TOOLS FOR FITXERS TAB -->
      <template v-else-if="store.activeTab === 'upload'">
        <div class="ribbon-group-card">
          <div class="ribbon-group-body" style="display: flex; align-items: center; gap: 6px; height: 60px;">
            <button class="btn btn-secondary" style="padding: 4px 10px; font-size: 0.72rem; height: 48px; display: flex; flex-direction: column; align-items: center; justify-content: center; gap: 2px;" @click="loadDemo" :disabled="loadingDemo" title="✨ Carrega fitxers de demostració per provar l'aplicació">
              <svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="m12 3-1.912 5.813a2 2 0 0 1-1.275 1.275L3 12l5.813 1.912a2 2 0 0 1 1.275 1.275L12 21l1.912-5.813a2 2 0 0 1 1.275-1.275L21 12l-5.813-1.912a2 2 0 0 1-1.275-1.275L12 3z"/></svg>
              <span v-if="store.config.showButtonTexts">Carrega Demo</span>
            </button>
            <button class="btn btn-secondary" style="padding: 4px 10px; font-size: 0.72rem; height: 48px; display: flex; flex-direction: column; align-items: center; justify-content: center; gap: 2px;" @click="store.showExcelImportModal = true" :disabled="!store.excelJsonData" title="🔍 Inspecciona el resum d'importació i les dades d'Excel carregades">
              <svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z"/><polyline points="14 2 14 8 20 8"/><circle cx="11.5" cy="14.5" r="2.5"/><path d="M13.3 16.3 15 18"/></svg>
              <span v-if="store.config.showButtonTexts">Inspecciona Excel</span>
            </button>
            <button class="btn btn-secondary" style="padding: 4px 10px; font-size: 0.72rem; height: 48px; display: flex; flex-direction: column; align-items: center; justify-content: center; gap: 2px;" @click="openHierarchyModal" :disabled="!store.excelJsonData" title="⚙️ Configura les relacions pare-fill i la jerarquia dels fulls d'Excel">
              <svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="12" r="3"/><path d="M19.4 15a1.65 1.65 0 0 0 .33 1.82l.06.06a2 2 0 0 1 0 2.83 2 2 0 0 1-2.83 0l-.06-.06a1.65 1.65 0 0 0-1.82-.33 1.65 1.65 0 0 0-1 1.51V21a2 2 0 0 1-2 2 2 2 0 0 1-2-2v-.09A1.65 1.65 0 0 0 9 19.4a1.65 1.65 0 0 0-1.82.33l-.06.06a2 2 0 0 1-2.83 0 2 2 0 0 1 0-2.83l.06-.06a1.65 1.65 0 0 0 .33-1.82 1.65 1.65 0 0 0-1.51-1H3a2 2 0 0 1-2-2 2 2 0 0 1 2-2h.09A1.65 1.65 0 0 0 4.6 9a1.65 1.65 0 0 0-.33-1.82l-.06-.06a2 2 0 0 1 0-2.83 2 2 0 0 1 2.83 0l.06.06a1.65 1.65 0 0 0 1.82.33H9a1.65 1.65 0 0 0 1-1.51V3a2 2 0 0 1 2-2 2 2 0 0 1 2 2v.09a1.65 1.65 0 0 0 1 1.51 1.65 1.65 0 0 0 1.82-.33l.06-.06a2 2 0 0 1 2.83 0 2 2 0 0 1 0 2.83l-.06.06a1.65 1.65 0 0 0-.33 1.82V9a1.65 1.65 0 0 0 1.51 1H21a2 2 0 0 1 2 2 2 2 0 0 1-2 2h-.09a1.65 1.65 0 0 0-1.51 1z"/></svg>
              <span v-if="store.config.showButtonTexts">Relacions Excel</span>
            </button>
            <button class="btn btn-primary" style="padding: 4px 10px; font-size: 0.72rem; height: 48px; display: flex; flex-direction: column; align-items: center; justify-content: center; gap: 2px;" @click="downloadAllProjectFiles" title="📥 Descarrega el paquet ZIP del projecte sencer">
              <svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"/><polyline points="7 10 12 15 17 10"/><line x1="12" y1="15" x2="12" y2="3"/></svg>
              <span v-if="store.config.showButtonTexts">Exporta ZIP</span>
            </button>
          </div>
          <div class="ribbon-group-label">ACCIONS FITXERS</div>
        </div>
      </template>

      <!-- TOOLS FOR PREVISUALITZACIÓ TAB -->
      <template v-else-if="store.activeTab === 'preview'">
        <div class="ribbon-group-card">
          <div class="ribbon-group-body" style="display: flex; align-items: center; height: 60px;">
            <div class="segmented-control" style="display: inline-flex; border: 1px solid var(--border-color); border-radius: 4px; padding: 1px; background: var(--bg-primary);">
              <button
                class="btn-segment"
                :class="{ active: store.previewViewMode === 'markdown' }"
                @click="store.setPreviewViewMode('markdown')"
                style="padding: 2px 8px; font-size: 0.72rem; border: none; background: transparent; cursor: pointer; border-radius: 3px; color: var(--text-primary); display: inline-flex; align-items: center; gap: 4px;"
                title="Mostra només el Markdown"
              >
                <svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z"/><polyline points="14 2 14 8 20 8"/><line x1="8" y1="13" x2="16" y2="13"/><line x1="8" y1="17" x2="16" y2="17"/></svg>
                <span v-if="store.config.showButtonTexts">Markdown</span>
              </button>
              <button
                class="btn-segment"
                :class="{ active: store.previewViewMode === 'html' }"
                @click="store.setPreviewViewMode('html')"
                style="padding: 2px 8px; font-size: 0.72rem; border: none; background: transparent; cursor: pointer; border-radius: 3px; color: var(--text-primary); display: inline-flex; align-items: center; gap: 4px;"
                title="Mostra només l'HTML"
              >
                <svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M2 12s3-7 10-7 10 7 10 7-3 7-10 7-10-7-10-7Z"/><circle cx="12" cy="12" r="3"/></svg>
                <span v-if="store.config.showButtonTexts">HTML</span>
              </button>
              <button
                class="btn-segment"
                :class="{ active: store.previewViewMode === 'both' }"
                @click="store.setPreviewViewMode('both')"
                style="padding: 2px 8px; font-size: 0.72rem; border: none; background: transparent; cursor: pointer; border-radius: 3px; color: var(--text-primary); display: inline-flex; align-items: center; gap: 4px;"
                title="Mostra els dos panells"
              >
                <svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect x="3" y="3" width="7" height="18" rx="1"/><rect x="14" y="3" width="7" height="18" rx="1"/></svg>
                <span v-if="store.config.showButtonTexts">Ambdós</span>
              </button>
            </div>
          </div>
          <div class="ribbon-group-label">VISTA</div>
        </div>

        <div class="ribbon-group-card">
          <div class="ribbon-group-body" style="display: flex; align-items: center; gap: 6px; height: 60px;">
            <button class="btn btn-success" style="padding: 4px 12px; font-size: 0.75rem; height: 48px; font-weight: bold; display: flex; align-items: center; gap: 6px;" :disabled="store.generating" @click="store.editorActions?.emitGenerate && store.editorActions.emitGenerate()" title="⚡ Compila la plantilla i genera els documents finals">
              <svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><polygon points="13 2 3 14 12 14 11 22 21 10 12 10 13 2"/></svg>
              <span v-if="store.config.showButtonTexts">Genera Documents Finals</span>
            </button>
          </div>
          <div class="ribbon-group-label">COMPILACIÓ</div>
        </div>
      </template>

    </div>

    <!-- Single Unified 36px Super-Toolbar (Maximized Mode: 3 Horizontal Groups) -->
    <div v-if="store.isMaximized" style="display: flex; align-items: center; justify-content: space-between; background: var(--bg-secondary); border-bottom: 2px solid var(--border-color); padding: 0 8px; flex-shrink: 0; min-height: 36px; height: 36px; box-shadow: var(--shadow-sm); gap: 8px; flex-wrap: nowrap; overflow-x: auto; white-space: nowrap;">
      
      <!-- GRUP 1: Projecte / Fitxer (Esquerra) -->
      <div style="display: flex; align-items: center; gap: 4px; flex-shrink: 0;">
        <button class="btn btn-secondary" style="padding: 2px 6px; font-size: 0.72rem; height: 26px; font-weight: 700; display: inline-flex; align-items: center; gap: 4px;" @click="openProjectsModal" title="Gestiona Projectes (Projecte actual: {{ currentProjectName }})">
          <svg xmlns="http://www.w3.org/2000/svg" width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M22 19a2 2 0 0 1-2 2H4a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h5l2 3h9a2 2 0 0 1 2 2z"/></svg>
          <span style="font-family: monospace; font-size: 0.78rem;">{{ currentProjectName }}</span>
        </button>

        <span style="color: var(--text-muted); font-size: 0.75rem;">/</span>

        <select 
          :value="activeDocName" 
          @change="switchActiveDocument($event.target.value)" 
          class="data-input" 
          style="width: 155px; height: 26px; font-size: 0.78rem; font-weight: bold; padding: 1px 4px;"
          title="Document de Treball"
        >
          <option v-for="dName in documentsList" :key="dName" :value="dName">
            {{ dName }}
          </option>
        </select>
        
        <button class="btn btn-secondary" style="padding: 2px 5px; font-size: 0.72rem; height: 26px; display: inline-flex; align-items: center;" @click="createNewDocument" title="Crea un nou document en aquest projecte">
          <svg xmlns="http://www.w3.org/2000/svg" width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><line x1="12" y1="5" x2="12" y2="19"/><line x1="5" y1="12" x2="19" y2="12"/></svg>
        </button>

        <button 
          v-if="activeDocName !== 'Document Principal'" 
          class="btn btn-secondary text-danger" 
          style="padding: 2px 5px; font-size: 0.72rem; height: 26px; border-color: rgba(239, 68, 68, 0.2); background: transparent; display: inline-flex; align-items: center;" 
          @click="deleteDocument(activeDocName)"
          title="Elimina el document actual"
        >
          <svg xmlns="http://www.w3.org/2000/svg" width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><polyline points="3 6 5 6 21 6"/><path d="M19 6v14a2 2 0 0 1-2 2H7a2 2 0 0 1-2-2V6m3 0V4a2 2 0 0 1 2-2h4a2 2 0 0 1 2 2v2"/></svg>
        </button>

        <button 
          class="btn btn-primary" 
          :style="saveStatus === 'modified' ? 'padding: 2px 7px; font-size: 0.72rem; height: 26px; font-weight: 700; background: #d97706; color: white; border: none; display: inline-flex; align-items: center;' : 'padding: 2px 7px; font-size: 0.72rem; height: 26px; font-weight: 600; border: none; background: var(--color-primary); display: inline-flex; align-items: center;'" 
          @click="manualSave" 
          title="Desa el document (Ctrl+S)"
        >
          <svg xmlns="http://www.w3.org/2000/svg" width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M19 21H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h11l5 5v11a2 2 0 0 1-2 2z"/><polyline points="17 21 17 13 7 13 7 21"/><polyline points="7 3 7 8 15 8"/></svg>
        </button>

        <!-- Version History Navigator Button (Prominent next to Save) -->
        <button 
          type="button"
          class="btn btn-secondary" 
          style="padding: 2px 8px; font-size: 0.72rem; height: 26px; font-weight: 700; display: inline-flex; align-items: center; gap: 4px; background: var(--bg-tertiary); border: 1px solid var(--border-color); color: var(--text-primary);" 
          @click="isHistoryModalOpen = true" 
          title="Obre el navegador d'històric de versions i punts de control"
        >
          <svg xmlns="http://www.w3.org/2000/svg" width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" style="color: var(--color-primary);"><circle cx="12" cy="12" r="10"/><polyline points="12 6 12 12 16 14"/></svg>
          <span>Històric</span>
        </button>

        <span 
          v-if="saveStatus === 'saved'" 
          style="display: inline-flex; align-items: center; font-size: 0.68rem; font-weight: 600; color: var(--color-success); background: var(--color-success-light); padding: 1px 5px; border-radius: 8px; border: 1px solid var(--color-success);"
          title="Desat"
        >
          Desat
        </span>
        <span 
          v-else-if="saveStatus === 'modified'" 
          style="display: inline-flex; align-items: center; font-size: 0.68rem; font-weight: 600; color: #b45309; background: #fef3c7; padding: 1px 5px; border-radius: 8px; border: 1px solid #f59e0b;"
          title="Modificat"
        >
          Modificat
        </span>
        <span
          v-else-if="saveStatus === 'saving'"
          style="display: inline-flex; align-items: center; font-size: 0.68rem; font-weight: 600; color: var(--color-primary); background: var(--color-primary-light); padding: 1px 5px; border-radius: 8px; border: 1px solid var(--color-primary);"
          class="loading-pulse"
        >
          Desant...
        </span>
        <span
          v-else-if="saveStatus === 'error'"
          style="display: inline-flex; align-items: center; font-size: 0.68rem; font-weight: 700; color: white; background: var(--color-danger); padding: 1px 5px; border-radius: 8px; border: 1px solid var(--color-danger); cursor: help;"
          title="Els últims canvis NO s'han pogut desar. Vegeu el registre d'activitat."
        >
          Error en desar
        </span>
      </div>

      <span style="border-left: 1px solid var(--border-color); height: 18px; flex-shrink: 0;"></span>

      <!-- GRUP 2: Eina Activa (Accions Contextuals de Plantilla o Dades) (Centre) -->
      <div style="display: flex; align-items: center; gap: 4px; flex-shrink: 0; flex: 1; justify-content: center;">
        
        <!-- Contextual Actions when Tab is Plantilla (Jinja2) -->
        <template v-if="store.activeTab === 'template'">
          <button
            style="padding: 2px 6px; font-size: 0.72rem; height: 26px; display: inline-flex; align-items: center;"
            :class="(store.editorActions?.getActiveTab && store.editorActions.getActiveTab() === 'visual') ? 'btn-primary' : 'btn-secondary'"
            @click="store.editorActions?.switchEditorTab && store.editorActions.switchEditorTab('visual')"
            title="Editor Visual (WYSIWYG)"
          >
            <svg xmlns="http://www.w3.org/2000/svg" width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M2 12s3-7 10-7 10 7 10 7-3 7-10 7-10-7-10-7Z"/><circle cx="12" cy="12" r="3"/></svg>
          </button>

          <button
            style="padding: 2px 6px; font-size: 0.72rem; height: 26px; display: inline-flex; align-items: center;"
            :class="(store.editorActions?.getActiveTab && store.editorActions.getActiveTab() === 'code') ? 'btn-primary' : 'btn-secondary'"
            @click="store.editorActions?.switchEditorTab && store.editorActions.switchEditorTab('code')"
            title="Codi Markdown + Jinja2"
          >
            <svg xmlns="http://www.w3.org/2000/svg" width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><polyline points="16 18 22 12 16 6"/><polyline points="8 6 2 12 8 18"/></svg>
          </button>

          <button 
            class="btn-secondary" 
            style="padding: 2px 6px; font-size: 0.72rem; height: 26px; display: inline-flex; align-items: center;"
            @click="store.editorActions?.openMetadataModal && store.editorActions.openMetadataModal()"
            title="Metadades Pandoc (Títol, autor, data, índex...)"
          >
            <svg xmlns="http://www.w3.org/2000/svg" width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M20.59 13.41l-7.17 7.17a2 2 0 0 1-2.83 0L2 12V2h10l8.59 8.59a2 2 0 0 1 0 2.82z"/><line x1="7" y1="7" x2="7.01" y2="7"/></svg>
          </button>

          <template v-if="!store.editorActions?.getActiveTab || store.editorActions.getActiveTab() === 'visual'">
            <select style="width: auto; height: 26px; padding: 1px 4px; font-size: 0.75rem;" @change="store.editorActions?.formatBlock && store.editorActions.formatBlock($event.target.value); $event.target.value = '';" title="Format de paràgraf">
              <option value="">Format...</option>
              <option value="H1">Títol 1 (#)</option>
              <option value="H2">Títol 2 (##)</option>
              <option value="H3">Títol 3 (###)</option>
              <option value="H4">Títol 4 (####)</option>
              <option value="H5">Títol 5 (#####)</option>
              <option value="H6">Títol 6 (######)</option>
              <option value="P">Paràgraf normal (p)</option>
            </select>

            <button class="btn-secondary" style="padding: 2px 6px; font-size: 0.72rem; height: 26px; font-weight: bold;" @click="store.editorActions?.formatDoc && store.editorActions.formatDoc('bold')" title="Negreta (Ctrl+B)"><b>B</b></button>
            <button class="btn-secondary" style="padding: 2px 6px; font-size: 0.72rem; height: 26px; font-style: italic;" @click="store.editorActions?.formatDoc && store.editorActions.formatDoc('italic')" title="Cursiva (Ctrl+I)"><i>I</i></button>
            <button class="btn-secondary" style="padding: 2px 6px; font-size: 0.72rem; height: 26px;" @click="store.editorActions?.insertList && store.editorActions.insertList('unordered')" title="Llista de punts">•</button>
            <button class="btn-secondary" style="padding: 2px 6px; font-size: 0.72rem; height: 26px;" @click="store.editorActions?.insertList && store.editorActions.insertList('ordered')" title="Llista numerada">1.</button>
            <button class="btn-secondary" style="padding: 2px 6px; font-size: 0.72rem; height: 26px; display: inline-flex; align-items: center;" @click="store.editorActions?.openTableModal && store.editorActions.openTableModal()" title="Insereix taula dinàmica o manual"><svg xmlns="http://www.w3.org/2000/svg" width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect width="18" height="18" x="3" y="3" rx="2"/><path d="M3 9h18M3 15h18M9 3v18"/></svg></button>
            <button class="btn-secondary" style="padding: 2px 6px; font-size: 0.72rem; height: 26px; display: inline-flex; align-items: center;" @click="store.editorActions?.openBlockModal && store.editorActions.openBlockModal('for')" title="Insereix bucle FOR"><svg xmlns="http://www.w3.org/2000/svg" width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M21 12a9 9 0 0 0-9-9 9.75 9.75 0 0 0-6.74 2.74L3 8"/><path d="M3 3v5h5"/><path d="M3 12a9 9 0 0 0 9 9 9.75 9.75 0 0 0 6.74-2.74L21 16"/><path d="M16 21h5v-5"/></svg></button>
            <button class="btn-secondary" style="padding: 2px 6px; font-size: 0.72rem; height: 26px; display: inline-flex; align-items: center;" @click="store.editorActions?.openBlockModal && store.editorActions.openBlockModal('if')" title="Insereix condicional IF"><svg xmlns="http://www.w3.org/2000/svg" width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><line x1="6" y1="3" x2="6" y2="15"/><circle cx="18" cy="6" r="3"/><circle cx="6" cy="18" r="3"/><path d="M18 9a9 9 0 0 1-9 9"/></svg></button>
            <button class="btn-secondary" style="padding: 2px 6px; font-size: 0.72rem; height: 26px; display: inline-flex; align-items: center;" @click="store.editorActions?.openBlockModal && store.editorActions.openBlockModal('macro')" title="Insereix un bloc MACRO reutilitzable"><svg xmlns="http://www.w3.org/2000/svg" width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><polyline points="16 18 22 12 16 6"/><polyline points="8 6 2 12 8 18"/></svg></button>
            <button class="btn-secondary" style="padding: 2px 6px; font-size: 0.72rem; height: 26px; display: inline-flex; align-items: center;" @click="store.editorActions?.openBlockModal && store.editorActions.openBlockModal('set')" title="Insereix un bloc SET (captura contingut en una variable)"><svg xmlns="http://www.w3.org/2000/svg" width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><line x1="5" y1="9" x2="19" y2="9"/><line x1="5" y1="15" x2="19" y2="15"/></svg></button>
            <button class="btn-secondary" style="padding: 2px 6px; font-size: 0.72rem; height: 26px; font-weight: bold; color: var(--color-primary);" @click="store.editorActions?.openSpecialCharModal && store.editorActions.openSpecialCharModal()" title="Ω Insereix caràcters especials (guió llarg, espai no separable, etc.)">Ω</button>
          </template>

          <button class="btn-secondary" style="padding: 2px 6px; font-size: 0.72rem; height: 26px; display: inline-flex; align-items: center;" :disabled="!(store.editorActions?.canUndo && store.editorActions.canUndo())" @click="store.editorActions?.undo && store.editorActions.undo()" title="Desfer darrer canvi (Ctrl+Z)"><svg xmlns="http://www.w3.org/2000/svg" width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M3 7v6h6"/><path d="M21 17a9 9 0 0 0-9-9 9 9 0 0 0-6 2.3L3 13"/></svg></button>
          <button class="btn-secondary" style="padding: 2px 6px; font-size: 0.72rem; height: 26px; display: inline-flex; align-items: center;" :disabled="!(store.editorActions?.canRedo && store.editorActions.canRedo())" @click="store.editorActions?.redo && store.editorActions.redo()" title="Refer canvi (Ctrl+Y)"><svg xmlns="http://www.w3.org/2000/svg" width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M21 7v6h-6"/><path d="M3 17a9 9 0 0 1 9-9 9 9 0 0 1 6 2.3l3 2.7"/></svg></button>

          <button
            class="btn btn-success"
            style="padding: 2px 7px; font-size: 0.72rem; height: 26px; font-weight: 700; border: none; display: inline-flex; align-items: center;"
            :disabled="store.generating"
            @click="store.editorActions?.emitGenerate && store.editorActions.emitGenerate()"
            title="Genera els documents finals a partir d'aquesta plantilla"
          >
            <svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><polygon points="13 2 3 14 12 14 11 22 21 10 12 10 13 2"/></svg>
          </button>
        </template>

        <!-- Contextual Actions when Tab is Dades (Excel) -->
        <template v-else-if="store.activeTab === 'data'">
          <div class="segmented-control" style="display: inline-flex; border: 1px solid var(--border-color); border-radius: 4px; padding: 1px; background: var(--bg-tertiary);">
            <button 
              class="btn-segment" 
              :class="{ active: !store.dataActions?.getViewMode || store.dataActions.getViewMode() === 'complete' }"
              @click="store.dataActions?.setViewMode && store.dataActions.setViewMode('complete')"
              style="padding: 2px 6px; font-size: 0.72rem; border: none; background: transparent; cursor: pointer; border-radius: 3px; display: inline-flex; align-items: center;"
              title="Vista completa per fulls"
            >
              <svg xmlns="http://www.w3.org/2000/svg" width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect x="3" y="3" width="7" height="7"/><rect x="14" y="3" width="7" height="7"/><rect x="14" y="14" width="7" height="7"/><rect x="3" y="14" width="7" height="7"/></svg>
            </button>
            <button 
              class="btn-segment" 
              :class="{ active: store.dataActions?.getViewMode && store.dataActions.getViewMode() === 'compact' }"
              @click="store.dataActions?.setViewMode && store.dataActions.setViewMode('compact')"
              style="padding: 2px 6px; font-size: 0.72rem; border: none; background: transparent; cursor: pointer; border-radius: 3px; display: inline-flex; align-items: center;"
              title="Vista compacta de fulls"
            >
              <svg xmlns="http://www.w3.org/2000/svg" width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><line x1="8" y1="6" x2="21" y2="6"/><line x1="8" y1="12" x2="21" y2="12"/><line x1="8" y1="18" x2="21" y2="18"/><line x1="3" y1="6" x2="3.01" y2="6"/><line x1="3" y1="12" x2="3.01" y2="12"/><line x1="3" y1="18" x2="3.01" y2="18"/></svg>
            </button>
          </div>

          <button 
            class="btn btn-secondary" 
            style="padding: 2px 6px; font-size: 0.72rem; height: 26px; font-family: monospace; font-weight: bold;"
            @click="store.dataActions?.toggleJsonView && store.dataActions.toggleJsonView()"
            title="Commuta entre vista de taula i vista de codi JSON brut"
          >
            { }
          </button>

          <button 
            class="btn btn-primary" 
            style="padding: 2px 7px; font-size: 0.72rem; height: 26px; font-weight: 600; background-color: var(--color-success); border-color: var(--color-success); display: inline-flex; align-items: center;"
            @click="store.dataActions?.exportExcel && store.dataActions.exportExcel()"
            title="Desa els canvis i descarrega el fitxer Excel d'entrada actualitzat"
          >
            <svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"/><polyline points="7 10 12 15 17 10"/><line x1="12" y1="15" x2="12" y2="3"/></svg>
          </button>
        </template>

        <template v-else-if="store.activeTab === 'upload'">
          <button class="btn btn-secondary" style="padding: 2px 6px; font-size: 0.72rem; height: 26px; display: inline-flex; align-items: center;" @click="loadDemo" :disabled="loadingDemo" title="Carrega fitxers de demostració per provar l'aplicació">
            <svg xmlns="http://www.w3.org/2000/svg" width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="m12 3-1.912 5.813a2 2 0 0 1-1.275 1.275L3 12l5.813 1.912a2 2 0 0 1 1.275 1.275L12 21l1.912-5.813a2 2 0 0 1 1.275-1.275L21 12l-5.813-1.912a2 2 0 0 1-1.275-1.275L12 3z"/></svg>
          </button>
        </template>
      </div>

      <span style="border-left: 1px solid var(--border-color); height: 18px; flex-shrink: 0;"></span>

      <!-- GRUP 3: Aplicació (Dreta) -->
      <div style="display: flex; align-items: center; gap: 4px; flex-shrink: 0;">
        <!-- Active Workspace Tab Selector Dropdown -->
        <select 
          :value="store.activeTab" 
          @change="store.setActiveTab($event.target.value)" 
          class="data-input" 
          style="width: 175px; height: 26px; font-size: 0.78rem; font-weight: 700; padding: 1px 4px; background: var(--bg-tertiary); color: var(--color-primary); border-color: var(--color-primary);"
          title="Canvia de pestanya de treball"
        >
          <option value="upload">1. Fitxers</option>
          <option value="data">2. Dades (Excel)</option>
          <option value="template">3. Plantilla (Jinja2)</option>
          <option value="preview">4. Previsualització</option>
        </select>

        <button class="btn btn-secondary" style="padding: 2px 6px; font-size: 0.72rem; height: 26px; display: inline-flex; align-items: center;" @click="downloadAllProjectFiles" title="Descarrega tots els fitxers originals del projecte (ZIP)">
          <svg xmlns="http://www.w3.org/2000/svg" width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"/><polyline points="7 10 12 15 17 10"/><line x1="12" y1="15" x2="12" y2="3"/></svg>
        </button>

        <!-- Version History Navigator Button -->
        <button 
          type="button"
          class="btn btn-secondary" 
          style="padding: 2px 8px; font-size: 0.72rem; height: 26px; font-weight: 600; display: inline-flex; align-items: center; gap: 4px;" 
          @click="isHistoryModalOpen = true" 
          title="Obre el navegador d'històric de versions i punts de control"
        >
          <svg xmlns="http://www.w3.org/2000/svg" width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" style="color: var(--color-primary);"><circle cx="12" cy="12" r="10"/><polyline points="12 6 12 12 16 14"/></svg>
          <span>Històric</span>
        </button>

        <!-- Terminal Drawer Toggle -->
        <button class="btn-icon-only" :class="{ 'btn-active': isTerminalOpen }" @click="isTerminalOpen = !isTerminalOpen" title="Logs i incidències" style="width: 26px; height: 26px;">
          <svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-terminal"><polyline points="4 17 10 11 4 5"/><line x1="12" x2="20" y1="19" y2="19"/></svg>
        </button>

        <!-- Theme Toggle -->
        <button class="btn-icon-only" @click="toggleTheme" title="Canvia el tema (Clar/Fosc)" style="width: 26px; height: 26px;">
          <svg v-if="!isThemeDark" xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-sun"><circle cx="12" cy="12" r="4"/><path d="M12 2v2"/><path d="M12 20v2"/><path d="m4.93 4.93 1.41 1.41"/><path d="m17.66 17.66 1.41 1.41"/><path d="M2 12h2"/><path d="M20 12h2"/><path d="m6.34 17.66-1.41 1.41"/><path d="m19.07 4.93-1.41 1.41"/></svg>
          <svg v-else xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-moon"><path d="M12 3a6 6 0 0 0 9 9 9 9 0 1 1-9-9Z"/></svg>
        </button>

        <!-- Settings toggle -->
        <button class="btn-icon-only" @click="isSettingsOpen = true" title="Configuració avançada" style="width: 26px; height: 26px;">
          <svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-settings"><path d="M12.22 2h-.44a2 2 0 0 0-2 2v.18a2 2 0 0 1-1 1.73l-.43.25a2 2 0 0 1-2 0l-.15-.08a2 2 0 0 0-2.73.73l-.22.38a2 2 0 0 0 .73 2.73l.15.1a2 2 0 0 1 1 1.72v.51a2 2 0 0 1-1 1.74l-.15.09a2 2 0 0 0-.73 2.73l.22.38a2 2 0 0 0 2.73.73l.15-.08a2 2 0 0 1 2 0l.43.25a2 2 0 0 1 1 1.73V20a2 2 0 0 0 2 2h.44a2 2 0 0 0 2-2v-.18a2 2 0 0 1 1-1.73l.43-.25a2 2 0 0 1 2 0l.15.08a2 2 0 0 0 2.73-.73l.22-.39a2 2 0 0 0-.73-2.73l-.15-.08a2 2 0 0 1-1-1.74v-.5a2 2 0 0 1 1-1.74l.15-.1a2 2 0 0 0 .73-2.73l-.22-.38a2 2 0 0 0-2.73-.73l-.15.08a2 2 0 0 1-2 0l-.43-.25a2 2 0 0 1-1-1.73V4a2 2 0 0 0-2-2z"/><circle cx="12" cy="12" r="3"/></svg>
        </button>

        <!-- Restore Normal View Toggle Button -->
        <button 
          class="btn btn-secondary" 
          style="padding: 2px 6px; font-size: 0.72rem; height: 26px; font-weight: 600; display: inline-flex; align-items: center; gap: 3px;"
          @click="store.toggleMaximize"
          title="Restaura la vista normal de dues columnes"
        >
          🗗 Restaurar
        </button>
      </div>
    </div>

    <div class="container" :style="store.isMaximized ? 'padding: 6px 12px; gap: 0; height: calc(100vh - 42px);' : ''">

      <!-- Main Workspace Grid -->
      <div 
        class="main-grid" 
        :class="{ 'editor-maximized': store.isMaximized, 'sidebar-auto-hidden': isSidebarAutoHidden && !store.isMaximized }"
      >
        <!-- Sidebar Edge Hover Trigger Bar when Auto-Hidden -->
        <div 
          v-if="isSidebarAutoHidden && !store.isMaximized" 
          class="sidebar-edge-trigger" 
          @mouseenter="isSidebarHovered = true"
          title="Passa el cursor per mostrar el Tauler de Control"
        >
          <div style="writing-mode: vertical-rl; text-transform: uppercase; font-size: 0.65rem; font-weight: 700; color: var(--color-primary); letter-spacing: 1px; padding: 10px 2px; transform: rotate(180deg); user-select: none;">
            ◀ TAULER
          </div>
        </div>
        <!-- Control Card Panel -->
        <div 
          class="card control-panel-card" 
          v-show="!store.isMaximized"
          :class="{ 'auto-hidden': isSidebarAutoHidden, 'hovered': isSidebarHovered }"
          @mouseenter="isSidebarHovered = true"
          @mouseleave="isSidebarHovered = false"
        >
          <div class="card-title" style="display: flex; justify-content: space-between; align-items: center; border-bottom: 1px solid var(--border-color); padding-bottom: 0.5rem; margin-bottom: 0.25rem;">
            <div style="display: flex; align-items: center; gap: 6px;">
              <svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-sliders-horizontal"><line x1="21" x2="14" y1="4" y2="4"/><line x1="10" x2="3" y1="4" y2="4"/><line x1="21" x2="12" y1="12" y2="12"/><line x1="8" x2="3" y1="12" y2="12"/><line x1="21" x2="16" y1="20" y2="20"/><line x1="12" x2="3" y1="20" y2="20"/><line x1="14" x2="14" y1="2" y2="6"/><line x1="8" x2="8" y1="10" y2="14"/><line x1="12" x2="12" y1="18" y2="22"/></svg>
              <span style="font-weight: 700; font-size: 0.95rem;">Tauler de Control</span>
            </div>
            <button 
              type="button" 
              class="btn-icon-only" 
              style="width: 24px; height: 24px; font-size: 0.75rem; border: none; background: transparent;"
              @click="toggleSidebarAutoHide"
              :title="isSidebarAutoHidden ? 'Fixa el tauler de control' : 'Auto-amaga el tauler de control'"
            >
              📌
            </button>
          </div>

          <!-- Segmented Tab Switcher for Control Panel -->
          <div class="control-tab-switcher" style="margin-bottom: 0.5rem;">
            <button 
              type="button" 
              class="control-tab-btn" 
              :class="{ active: controlPanelTab === 'downloads' }"
              @click="controlPanelTab = 'downloads'"
            >
              📥 Descàrregues
            </button>
            <button 
              type="button" 
              class="control-tab-btn" 
              :class="{ active: controlPanelTab === 'outline' }"
              @click="controlPanelTab = 'outline'"
            >
              📑 Esquema <span v-if="documentOutline.length > 0" class="tab-badge">{{ documentOutline.length }}</span>
            </button>
          </div>

          <!-- Control Panel Content Container -->
          <div class="control-panel-body" style="flex: 1; display: flex; flex-direction: column; gap: 0.75rem; overflow-y: auto; min-height: 0;">
            
            <!-- Tab 1: Descàrregues -->
            <div v-if="controlPanelTab === 'downloads'" style="display: flex; flex-direction: column; gap: 0.75rem;">
              <div style="display: flex; flex-direction: column; gap: 0.75rem;">
                <button 
                  v-if="!store.enginesReady"
                  class="btn btn-secondary" 
                  @click="initEngines" 
                  :disabled="isLoading"
                >
                  <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" :class="{ 'loading-pulse': isLoading }"><path d="M21 12a9 9 0 1 1-6.219-8.56"/></svg>
                  {{ isLoading ? 'Inicialitzant...' : 'Inicialitza Motors (WASM)' }}
                </button>
                <span v-else style="font-size: 0.8rem; font-weight: bold; color: var(--color-success); text-align: center; display: block; padding: 0.4rem; background: var(--color-success-light); border: 1px solid var(--color-success); border-radius: 4px;">
                  ✓ Motors Inicialitzats (Pyodide + Pandoc)
                </span>

                <button 
                  class="btn btn-success" 
                  :disabled="!isGenerateReady || store.generating"
                  @click="generateDocuments"
                >
                  <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" :class="{ 'loading-pulse': store.generating }"><polygon points="6 3 20 12 6 21 6 3"/></svg>
                  {{ store.generating ? 'Generant...' : 'Genera Documents' }}
                </button>
              </div>

              <hr style="border: 0; border-top: 1px solid var(--border-color); margin: 0.5rem 0;">

              <!-- Downloads Area -->
              <div style="display: flex; flex-direction: column; gap: 0.75rem;">
                <label>Descàrregues Disponibles</label>
                <a v-if="dlJsonUrl" :href="dlJsonUrl" :download="'dades.json'" class="btn btn-secondary" style="justify-content: flex-start;">
                  <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" style="color:var(--color-primary)"><path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"/><polyline points="7 10 12 15 17 10"/><line x1="12" x2="12" y1="15" y2="3"/></svg>
                  Baixa dades JSON
                </a>
                <a v-if="dlMdUrl" :href="dlMdUrl" :download="store.outNameMd" class="btn btn-secondary" style="justify-content: flex-start;">
                  <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" style="color:var(--color-success)"><path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"/><polyline points="7 10 12 15 17 10"/><line x1="12" x2="12" y1="15" y2="3"/></svg>
                  Baixa Markdown (.md)
                </a>
                <a v-if="dlDocxUrl" :href="dlDocxUrl" :download="store.outNameDocx" class="btn btn-primary" style="justify-content: flex-start;">
                  <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" style="color:white"><path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"/><polyline points="7 10 12 15 17 10"/><line x1="12" x2="12" y1="15" y2="3"/></svg>
                  Baixa Document Word
                </a>
                <span v-if="!dlDocxUrl" style="font-size: 0.75rem; color: var(--text-muted); text-align: center;">
                  Executeu la generació per descarregar fitxers de sortida.
                </span>
              </div>

              <hr style="border: 0; border-top: 1px solid var(--border-color); margin: 0.5rem 0;">

              <!-- File configuration -->
              <div class="form-row">
                <label for="outNameDocx">Nom del fitxer de sortida DOCX</label>
                <input type="text" id="outNameDocx" v-model="store.outNameDocx">
              </div>
              <div class="form-row">
                <label for="outNameMd">Nom del fitxer de sortida MD</label>
                <input type="text" id="outNameMd" v-model="store.outNameMd">
              </div>
            </div>

            <!-- Tab 2: Esquema -->
            <div v-else-if="controlPanelTab === 'outline'" style="display: flex; flex-direction: column; gap: 0.5rem; height: 100%;">
              <div style="display: flex; flex-direction: column; gap: 2px; margin-bottom: 0.25rem;">
                <div style="display: flex; justify-content: space-between; align-items: center;">
                  <label style="margin: 0; font-size: 0.82rem;">Estructura del Document</label>
                  <span style="font-size: 0.72rem; color: var(--text-muted); font-weight: 600;">{{ documentOutline.length }} elements</span>
                </div>
                <div style="font-size: 0.72rem; color: var(--color-primary); display: flex; align-items: center; gap: 4px; font-weight: 500;">
                  <span v-if="store.activeTab === 'template'" style="color: var(--color-warning);">📝 Mode Plantilla (variables Jinja2)</span>
                  <span v-else style="color: var(--color-success);">👁️ Mode Previsualització (processat)</span>
                </div>
              </div>

              <div v-if="documentOutline.length === 0" style="padding: 1.5rem 0.5rem; text-align: center; color: var(--text-muted); font-size: 0.8rem; background: var(--bg-tertiary); border-radius: var(--radius-md); border: 1px dashed var(--border-color);">
                <div style="font-size: 1.5rem; margin-bottom: 0.5rem;">📄</div>
                <p style="margin: 0; font-weight: 600; color: var(--text-primary);">Sense encapçalaments</p>
                <p style="margin: 0.35rem 0 0 0; line-height: 1.4;">
                  <span v-if="store.activeTab === 'template'">Afegiu encapçalaments (<code># H1</code>, <code>## H2</code>) a la plantilla.</span>
                  <span v-else>Genereu el document per veure l'arbre d'encapçalaments processat.</span>
                </p>
              </div>

              <div v-else class="outline-tree-container">
                <div 
                  v-for="item in documentOutline" 
                  :key="item.id"
                  class="outline-tree-item"
                  :class="`level-${item.level}`"
                  :style="{ paddingLeft: `${(item.level - 1) * 12 + 6}px` }"
                  @click="scrollToHeading(item)"
                  :title="item.isTemplate ? `Anar a la línia ${item.lineIndex + 1} de la plantilla` : `Anar a la secció: ${item.text}`"
                >
                  <span class="outline-level-badge" :class="`lvl-${item.level}`">H{{ item.level }}</span>
                  <span v-if="item.hasVariables" class="outline-var-badge" title="Conté variables dinàmiques Jinja2">{ }</span>
                  <span class="outline-item-text">{{ item.text }}</span>
                </div>
              </div>
            </div>

          </div>
        </div>

        <!-- Main Display Card Panel -->
        <div class="card main-display-card" style="flex: 1; display: flex; flex-direction: column; overflow: hidden; min-height: 0; padding: 0.25rem 0.5rem;">
          <!-- Tab: Uploads panel -->
          <div class="tab-content" :class="{ active: store.activeTab === 'upload' }" style="overflow-y: auto; padding-right: 6px;">
            <div class="upload-group">
              <div>
                <label>1. Full de càlcul de licitació (.xlsx)</label>
                <FileCard 
                  title="Arrossega l'Excel normalitzat aquí o fes clic per buscar-lo"
                  accept=".xlsx"
                  helperText="Format acceptat: .xlsx"
                  :file="store.excelFile || store.excelFileFake"
                  @file-loaded="onExcelLoaded"
                  @file-removed="store.resetExcel()"
                />
                <div v-if="store.excelFile || store.excelFileName" style="margin-top: 6px; display: flex; gap: 8px;">
                  <button 
                    class="btn btn-secondary" 
                    style="padding: 4px 10px; font-size: 0.76rem; display: inline-flex; align-items: center; gap: 5px;"
                    @click="reprocessExcelFile"
                    title="Força la re-interpretació de l'Excel des de zero amb el motor Python WASM per sincronitzar totes les dades"
                  >
                    <svg xmlns="http://www.w3.org/2000/svg" width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M21 2v6h-6"/><path d="M3 12a9 9 0 0 1 15-6.7L21 8"/><path d="M3 22v-6h6"/><path d="M21 12a9 9 0 0 1-15 6.7L3 16"/></svg>
                    Re-processa i Sincronitza Excel
                  </button>
                </div>
              </div>

              <div>
                <label>2. Plantilla Markdown amb Jinja2 (.md.j2)</label>
                <FileCard 
                  title="Arrossega la plantilla de Jinja2 aquí o fes clic per buscar-la"
                  accept=".j2,.md,.txt,.md.j2"
                  helperText="Formats acceptats: .md.j2, .j2, .md, .txt"
                  :file="store.templateFile || store.templateFileFake"
                  @file-loaded="onTemplateLoaded"
                  @file-removed="store.resetTemplate()"
                />
              </div>

              <div>
                <label>3. Document de referència d'estils (.docx - Opcional)</label>
                <FileCard 
                  title="Arrossega the document custom-reference aquí o fes clic"
                  accept=".docx"
                  helperText="Per defecte s'utilitzarà corporatiu-reference.docx si no es carrega cap fitxer"
                  :file="store.refDocFile || store.refDocFileFake"
                  @file-loaded="onRefDocLoaded"
                  @file-removed="store.resetRefDoc()"
                />
                <div class="checkbox-row" style="margin-top: 0.5rem;">
                  <input type="checkbox" id="chkUseDefaultRef" v-model="store.config.useDefaultRef">
                  <label for="chkUseDefaultRef" style="display:inline; margin:0; text-transform:none; font-weight:500; font-size:0.8rem;">
                    Usa automàticament corporatiu-reference.docx si no es proporciona cap document
                  </label>
                </div>
              </div>

              <div>
                <label>4. Restablir o Importar Projecte Sencer (.zip - Opcional)</label>
                <FileCard 
                  title="Arrossega o cerca un paquet ZIP de projecte descarregat"
                  accept=".zip"
                  helperText="Carrega i restaura automàticament l'estructura del projecte, l'Excel i totes les plantilles .md.j2"
                  @file-loaded="importProjectZip"
                />
              </div>
            </div>
          </div>

          <!-- Tab: Data Inspector -->
          <div class="tab-content" :class="{ active: store.activeTab === 'data' }" style="overflow-y: auto; height: 100%; min-height: 0; padding-right: 6px;">
            <DataInspector
              :remote-editing-paths="dataRemoteEditingPaths"
              @editing-path-change="handleEditingPathChange"
              :bind-cell-text="bindCellText"
              :set-local-cell-cursor="setLocalCellCursor"
              :remote-cell-cursors="remoteCellCursors"
            />
          </div>

          <!-- Tab: Template Editor -->
          <div class="tab-content" :class="{ active: store.activeTab === 'template' }" style="overflow: hidden; height: 100%; min-height: 0;">
            <TemplateEditor @generate="generateDocuments" :collab-peers="templateCollabPeers" @update-cursor="handleUpdateTemplateCursor" />
          </div>

          <!-- Tab: Document Previews -->
          <div class="tab-content" :class="{ active: store.activeTab === 'preview' }" style="overflow: hidden; height: 100%; min-height: 0;">
            <DocumentPreview />
          </div>
        </div>

      </div>
    </div>

    <!-- Advanced Configuration Modal -->
    <SettingsModal :isOpen="isSettingsOpen" @close="isSettingsOpen = false" />

    <!-- Post-Import Excel Inspection Modal -->
    <ExcelImportModal :isOpen="store.showExcelImportModal" @close="store.showExcelImportModal = false" @confirm="saveCurrentProject" />

    <!-- Warn Overwrite / Bind Excel Template Modal -->
    <div class="modal-overlay" v-if="showWarningModal" style="display: flex;">
      <div class="modal-content" style="max-width: 580px;">
        <div class="modal-header">
          <h3 style="border: none; padding-bottom: 0; margin: 0; color: var(--color-primary); display: flex; align-items: center; gap: 0.5rem;">
            📊 Carregar / Vincular fitxer Excel (.xlsx)
          </h3>
          <button class="btn-icon-only" style="border:none; background:none; font-size:1.5rem;" @click="closeWarning">&times;</button>
        </div>
        <div class="modal-body" style="padding-top: 0.5rem; display: flex; flex-direction: column; gap: 1rem;">
          <p style="margin: 0; font-size: 0.95rem; line-height: 1.5; color: var(--text-primary);">
            Ja hi ha dades al projecte actual. Com voleu procedir amb el nou fitxer Excel <strong style="color: var(--color-primary);">{{ pendingFile?.name }}</strong>?
          </p>
          
          <div style="display: flex; flex-direction: column; gap: 0.75rem;">
            <!-- Option A: Bind as Template only -->
            <button 
              class="btn btn-primary" 
              style="padding: 0.85rem 1rem; text-align: left; display: flex; flex-direction: column; align-items: flex-start; gap: 4px; background: var(--bg-tertiary); border: 2px solid var(--color-primary); color: var(--text-primary); cursor: pointer;"
              @click="bindExcelAsTemplateOnly(pendingFile)"
            >
              <div style="font-weight: 700; font-size: 0.9rem; color: var(--color-primary); display: flex; align-items: center; gap: 6px;">
                🔗 Opció A: Vincular com a plantilla Excel conservant les dades actuals
              </div>
              <div style="font-size: 0.8rem; color: var(--text-secondary); font-weight: normal; line-height: 1.4;">
                Substitueix el fitxer .xlsx original de referència per a les exportacions, però manté intactes totes les dades i canvis actuals de l'aplicació.
              </div>
            </button>

            <!-- Option B: Overwrite everything -->
            <button 
              class="btn btn-secondary" 
              style="padding: 0.85rem 1rem; text-align: left; display: flex; flex-direction: column; align-items: flex-start; gap: 4px; border: 1px solid var(--color-danger); background: rgba(239, 68, 68, 0.05); cursor: pointer;"
              @click="confirmOverwrite"
            >
              <div style="font-weight: 700; font-size: 0.9rem; color: var(--color-danger); display: flex; align-items: center; gap: 6px;">
                🔄 Opció B: Carregar i sobreescriure totes les dades des del nou Excel
              </div>
              <div style="font-size: 0.8rem; color: var(--text-secondary); font-weight: normal; line-height: 1.4;">
                Parseja de nou el fitxer Excel del disc i reemplaça totes les dades de l'Inspector de Dades pel contingut d'aquest nou fitxer.
              </div>
            </button>
          </div>

          <div style="background-color: var(--bg-tertiary); padding: 0.75rem; border-radius: 6px; border: 1px solid var(--border-color); display: flex; flex-direction: column; gap: 0.5rem;">
            <div style="font-size: 0.75rem; font-weight: bold; text-transform: uppercase; color: var(--text-muted); text-align: left;">
              Còpia de seguretat de les dades actuals:
            </div>
            <div style="display: flex; gap: 0.75rem;">
              <button class="btn btn-secondary" style="flex: 1; font-size: 0.8rem;" @click="downloadBackupJson">
                📦 Descarrega JSON
              </button>
              <button class="btn btn-secondary" style="flex: 1; font-size: 0.8rem;" @click="downloadBackupExcel" :disabled="isDownloadingExcel">
                {{ isDownloadingExcel ? '⚙️ Generant...' : '📊 Descarrega Excel' }}
              </button>
            </div>
          </div>
        </div>
        <div class="modal-footer" style="display: flex; justify-content: flex-end; gap: 0.75rem; padding-top: 0.75rem; border-top: 1px solid var(--border-color); margin-top: 0.5rem;">
          <button class="btn btn-secondary" @click="closeWarning">Cancel·la</button>
        </div>
      </div>
    </div>

    <!-- Projects Manager Modal -->
    <div class="modal-overlay" v-if="isProjectsModalOpen" style="display: flex; z-index: 1050;">
      <div class="modal-content" style="max-width: 500px; width: 90%; max-height: 80vh; display: flex; flex-direction: column;">
        <div class="modal-header">
          <h3 style="border: none; padding-bottom: 0; margin: 0; display: flex; align-items: center; gap: 0.5rem;">
            📂 Gestió de Projectes (Local)
          </h3>
          <button class="btn-icon-only" style="border:none; background:none; font-size:1.5rem;" @click="isProjectsModalOpen = false">&times;</button>
        </div>
        
        <div class="modal-body" style="flex-grow: 1; overflow-y: auto; padding: 1rem 0; display: flex; flex-direction: column; gap: 1rem;">
          <div style="display: flex; justify-content: space-between; align-items: center; padding: 0 1.25rem;">
            <span style="font-size: 0.85rem; color: var(--text-secondary); font-weight: 500;">Crea un projecte de dades net:</span>
            <button class="btn btn-primary" style="width: auto; padding: 6px 14px; font-size: 0.8rem; display: flex; align-items: center; gap: 4px;" @click="createNewProject">
              ➕ Nou Projecte
            </button>
          </div>

          <div v-if="isCollabSupported" style="display: flex; justify-content: space-between; align-items: center; padding: 0 1.25rem;">
            <span style="font-size: 0.85rem; color: var(--text-secondary); font-weight: 500;">Carrega un projecte compartit per un company:</span>
            <button class="btn btn-secondary" style="width: auto; padding: 6px 14px; font-size: 0.8rem; display: flex; align-items: center; gap: 4px;" @click="handleLoadProjectFromCollabFolder">
              📁 Carrega des de Carpeta
            </button>
          </div>

          <div style="border-top: 1px solid var(--border-color); padding: 1rem 1.25rem 0;">
            <div style="font-size: 0.8rem; font-weight: bold; text-transform: uppercase; color: var(--text-muted); margin-bottom: 8px; text-align: left;">
              Projectes Desats:
            </div>
            
            <div style="display: flex; flex-direction: column; gap: 8px;">
              <div 
                v-for="pName in savedProjectsList" 
                :key="pName" 
                style="display: flex; align-items: center; justify-content: space-between; padding: 8px 12px; border-radius: 8px; border: 1px solid var(--border-color); transition: background 0.15s; background: var(--bg-secondary);"
                :style="{ borderColor: pName === currentProjectName ? 'var(--color-primary)' : 'var(--border-color)', background: pName === currentProjectName ? 'rgba(59, 130, 246, 0.05)' : 'var(--bg-secondary)' }"
              >
                <div style="display: flex; flex-direction: column; gap: 2px;">
                  <span style="font-size: 0.95rem; font-weight: 600; font-family: monospace; color: var(--text-primary); display: flex; align-items: center; gap: 6px;">
                    <span
                      v-if="isProjectCloudLinked(pName)"
                      title="Sincronitzat amb el núvol"
                      style="color: var(--color-success, #16a34a); font-size: 0.85rem;"
                    >✅</span>
                    <span
                      v-else-if="workspaceCloudStatus.find(p => p.name === pName)?.hasPendingConflict"
                      title="Conflicte de nom pendent de resoldre amb el núvol (obre Col·laboració)"
                      style="color: var(--color-warning, #d97706); font-size: 0.85rem;"
                    >⚠️</span>
                    <span
                      v-else-if="cloudAuthStatus !== 'unconfigured'"
                      title="Encara no sincronitzat amb el núvol"
                      style="color: var(--text-muted); font-size: 0.85rem;"
                    >☁️</span>
                    {{ pName }}
                    <span v-if="pName === currentProjectName" style="color: var(--color-primary); font-size: 0.75rem; font-weight: bold; margin-left: 2px;">
                      (Actiu)
                    </span>
                  </span>
                </div>

                <div style="display: flex; gap: 6px;">
                  <button 
                    class="btn btn-secondary" 
                    style="padding: 4px 8px; font-size: 0.75rem; width: auto;" 
                    @click="loadProject(pName)"
                    :disabled="pName === currentProjectName"
                  >
                    Carrega
                  </button>
                  <button 
                    class="btn btn-secondary text-danger" 
                    style="padding: 4px 8px; font-size: 0.75rem; width: auto; border-color: rgba(239, 68, 68, 0.2); background: transparent;" 
                    @click="deleteProject(pName)"
                    v-if="pName !== 'Default'"
                  >
                    🗑️
                  </button>
                </div>
              </div>
            </div>
          </div>
        </div>
        
        <div class="modal-footer" style="display: flex; justify-content: flex-end; padding-top: 1rem; border-top: 1px solid var(--border-color); margin-top: 1rem;">
          <button class="btn btn-secondary" @click="isProjectsModalOpen = false">Tanca</button>
        </div>
      </div>
    </div>

    </div>

    <!-- Terminal Logs Sliding Side Drawer -->
    <div 
      class="logs-drawer-overlay" 
      :class="{ open: isTerminalOpen }" 
      @click="isTerminalOpen = false"
    >
      <div 
        class="logs-drawer-content" 
        @click.stopPropagation
      >
        <div class="logs-drawer-header">
          <div style="display: flex; align-items: center; gap: 8px;">
            <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-terminal"><polyline points="4 17 10 11 4 5"/><line x1="12" x2="20" y1="19" y2="19"/></svg>
            <h3 style="margin: 0; font-size: 1.1rem; border: none; padding-bottom: 0;">Terminal de Logs i Incidències</h3>
          </div>
          <button class="btn-icon-only" style="border:none; background:none; font-size:1.5rem; cursor: pointer;" @click="isTerminalOpen = false">&times;</button>
        </div>
        
        <div class="logs-drawer-body">
          <TerminalLog />
        </div>
      </div>
    </div>

    <!-- Conversion Error Modal with Copy to Clipboard -->
    <div v-if="store.isConversionErrorModalOpen && store.lastConversionError" class="modal-overlay error-modal-overlay" @click.self="store.clearConversionError()">
      <div class="modal-card conversion-error-card">
        <div class="modal-header conversion-error-header">
          <div class="error-header-title">
            <span class="error-icon">⚠️</span>
            <h3>{{ store.lastConversionError.title || 'Error de conversió Jinja2' }}</h3>
          </div>
          <button class="btn-icon" style="background:none; border:none; font-size:1.4rem; cursor:pointer;" @click="store.clearConversionError()" title="Tancar">✕</button>
        </div>

        <div class="modal-body conversion-error-body">
          <div v-if="store.lastConversionError.line" class="error-line-badge">
            📍 Línia afectada a la plantilla: <strong>Línia {{ store.lastConversionError.line }}</strong>
          </div>

          <div class="error-message-box">
            <p class="error-message-text">{{ store.lastConversionError.message }}</p>
          </div>

          <div class="error-traceback-section">
            <div class="traceback-header">
              <span>Detall tècnic de l'error (Traceback Python):</span>
              <button class="btn btn-sm btn-secondary copy-error-btn" @click="copyErrorToClipboard">
                <span v-if="errorCopied">✓ Copiat al portaretalls!</span>
                <span v-else>📋 Copiar error al portaretalls</span>
              </button>
            </div>
            <pre class="traceback-content"><code>{{ store.lastConversionError.traceback }}</code></pre>
          </div>
        </div>

        <div class="modal-footer conversion-error-footer">
          <button class="btn btn-secondary" @click="copyErrorToClipboard">
            <span v-if="errorCopied">✓ Error Copiat</span>
            <span v-else>📋 Copiar al portaretalls</span>
          </button>
          <button class="btn btn-primary" @click="store.clearConversionError()">
            Tancar i revisar plantilla
          </button>
        </div>
      </div>
    </div>

    <!-- Hierarchy & Relationship Configuration Modal -->
    <div class="modal-overlay" :style="{ display: isHierarchyModalOpen ? 'flex' : 'none' }" style="z-index: 1050;">
      <div class="modal-content" style="max-width: 960px; width: 95%; max-height: 88vh; display: flex; flex-direction: column;">
        <div class="modal-header">
          <h3 style="border: none; padding-bottom: 0; margin: 0; display: flex; align-items: center; gap: 8px;">
            <span style="color: var(--color-primary); font-size: 1.2rem;">⚙️</span>
            <span>Configuració i Reconciliació de Relacions d'Excel</span>
          </h3>
          <button class="btn-icon-only" style="border:none; background:none; font-size:1.5rem; cursor: pointer;" @click="isHierarchyModalOpen = false">&times;</button>
        </div>
        
        <div class="modal-body" style="display: flex; flex-direction: column; gap: 1rem; overflow-y: auto; padding: 1rem 0;">
          <div style="padding: 10px 14px; background: rgba(0, 122, 255, 0.08); border: 1px solid rgba(0, 122, 255, 0.25); border-radius: 8px; font-size: 0.82rem; color: var(--text-primary); line-height: 1.5;">
            ℹ️ <b>Reconciliació de Relacions Pare-Fill i Columnes de Vinculació:</b> Selecciona l'<b>Entitat Pare</b> per a cada full i indica quina <b>Columna Pare</b> es relaciona amb quina <b>Columna Fill</b> (ex: <i>idPartida</i> ➔ <i>idPartida</i> o <i>refPartida</i>). En desar, els canvis es gravaran directament a les pestanyes i metadades del teu full d'Excel (.xlsx).
          </div>

          <table style="width: 100%; border-collapse: collapse; font-size: 0.82rem;">
            <thead>
              <tr style="background: var(--bg-tertiary); text-align: left;">
                <th style="padding: 8px; border: 1px solid var(--border-color); width: 140px;">Full a l'Excel</th>
                <th style="padding: 8px; border: 1px solid var(--border-color); width: 100px;">Nom Entitat</th>
                <th style="padding: 8px; border: 1px solid var(--border-color); width: 150px;">Entitat Pare</th>
                <th style="padding: 8px; border: 1px solid var(--border-color);">Relació de Columnes (Pare ➔ Fill)</th>
                <th style="padding: 8px; border: 1px solid var(--border-color); width: 160px;">Ruta Jinja2</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="item in hierarchyRows" :key="item.raw_name">
                <td style="padding: 8px; border: 1px solid var(--border-color); font-family: var(--font-mono); font-weight: 600;">
                  {{ item.raw_name }}
                </td>
                <td style="padding: 8px; border: 1px solid var(--border-color);">
                  <input type="text" v-model="item.clean_name" style="width: 100%; padding: 4px 6px; font-family: var(--font-mono); font-size: 0.8rem; border-radius: 4px; border: 1px solid var(--border-color);">
                </td>
                <td style="padding: 8px; border: 1px solid var(--border-color);">
                  <select v-model="item.parent_path" style="width: 100%; padding: 4px 6px; font-size: 0.8rem; border-radius: 4px; border: 1px solid var(--border-color); background: var(--bg-primary); color: var(--text-primary);">
                    <option value="">-- Primer Nivell (Arrel) --</option>
                    <option v-for="p in getAvailableParents(item.raw_name)" :key="p.path" :value="p.path">
                      {{ p.label }}
                    </option>
                  </select>
                </td>
                <td style="padding: 8px; border: 1px solid var(--border-color);">
                  <div v-if="item.parent_path" style="display: flex; align-items: center; gap: 6px; flex-wrap: nowrap;">
                    <select v-model="item.parent_ref_key" style="flex: 1; padding: 4px 6px; font-size: 0.78rem; font-family: var(--font-mono); border-radius: 4px; border: 1px solid var(--border-color); background: var(--bg-primary); color: var(--text-primary);" title="Columna Clau de l'Entitat Pare">
                      <option value="">-- Columna Pare --</option>
                      <option v-for="col in getParentHeadersFor(item)" :key="col" :value="col">{{ col }}</option>
                    </select>

                    <span style="font-weight: bold; color: var(--color-primary); font-size: 0.9rem;">➔</span>

                    <select v-model="item.child_ref_key" style="flex: 1; padding: 4px 6px; font-size: 0.78rem; font-family: var(--font-mono); border-radius: 4px; border: 1px solid var(--border-color); background: var(--bg-primary); color: var(--text-primary);" title="Columna Clau de l'Entitat Fill">
                      <option value="">-- Columna Fill --</option>
                      <option v-for="col in getRowHeaders(item)" :key="col" :value="col">{{ col }}</option>
                    </select>
                  </div>
                  <div v-else style="color: var(--text-muted); font-size: 0.75rem; font-style: italic;">
                    -- Primer Nivell (Sense pare) --
                  </div>
                </td>
                <td style="padding: 8px; border: 1px solid var(--border-color); font-family: var(--font-mono); font-weight: bold; color: var(--color-primary);">
                  {{ computeJinjaPath(item) }}
                </td>
              </tr>
            </tbody>
          </table>
        </div>

        <div class="modal-footer" style="display: flex; justify-content: space-between; align-items: center; margin-top: 1rem;">
          <span style="font-size: 0.75rem; color: var(--text-muted);">Els canvis es desaran directament a les pestanyes i metadades del full d'Excel (.xlsx).</span>
          <div style="display: flex; gap: 8px;">
            <button class="btn btn-secondary" style="width: auto;" @click="isHierarchyModalOpen = false">Cancel·lar</button>
            <button class="btn btn-primary" style="width: auto; display: flex; align-items: center; gap: 6px;" @click="applyHierarchyChanges" :disabled="savingHierarchy">
              <span>💾 Desar Canvis a l'Excel (.xlsx) i Re-aplicar</span>
            </button>
          </div>
        </div>
      </div>
    </div>

    <!-- Version History Navigator Modal -->
    <VersionHistoryModal
      :is-open="isHistoryModalOpen"
      :history-data="historyData"
      :reconstruct-state="reconstructStateForEntry"
      @close="isHistoryModalOpen = false"
      @restore="restoreVersion($event.state, $event.mode, $event.displayTime)"
      @create-snapshot="createSnapshot('manual', $event)"
    />

    <!-- Folder-based Collaboration Panel -->
    <CollabPanel
      :is-open="isCollabPanelOpen"
      :is-collab-supported="isCollabSupported"
      :folder-status="collabFolderStatus"
      :folder-name="collabFolderName"
      :display-name="collabDisplayName"
      :connected-peers="collabConnectedPeers"
      :activity-log="collabActivityLog"
      :realtime-status="collabRealtimeStatus"
      :realtime-error="collabRealtimeError"
      :realtime-room-id="collabRealtimeRoomId"
      :realtime-password="collabRealtimePassword"
      :realtime-doc-name="collabRealtimeDocName"
      :realtime-signaling-server="collabRealtimeSignalingServer"
      :realtime-peers="collabRealtimePeers"
      :realtime-pending-project-name="collabRealtimePendingProjectName"
      :realtime-transfer-progress="collabRealtimeTransferProgress"
      :cloud-auth-status="cloudAuthStatus"
      :cloud-current-user-email="cloudCurrentUser?.email || ''"
      :cloud-auth-error="cloudAuthError"
      :cloud-sync-status="cloudSyncStatus"
      :cloud-project-id="cloudProjectId"
      :cloud-sync-error="lastCloudSyncError"
      :cloud-activity-log="cloudActivityLog"
      :cloud-is-applying-initial-sync="isCloudApplyingInitialSync"
      :cloud-project-access="cloudProjectAccess"
      :is-cloud-project-owner="isCloudProjectOwner()"
      :my-cloud-projects="myCloudProjects"
      :pending-cloud-conflicts="pendingCloudConflicts"
      :workspace-cloud-status="workspaceCloudStatus"
      @close="isCollabPanelOpen = false"
      @resolve-cloud-conflict="handleResolveCloudConflict"
      @connect="handleConnectCollabFolder"
      @disconnect="disconnectCollabFolder"
      @request-permission="requestCollabPermission"
      @update-display-name="handleUpdateCollabDisplayName"
      @cloud-sign-in="handleCloudSignIn"
      @cloud-sign-out="handleCloudSignOut"
      @activate-cloud-sync="handleActivateCloudSync"
      @join-cloud-project="handleJoinCloudProject"
      @open-cloud-project="handleOpenCloudProjectFromListing"
      @deactivate-cloud-sync="handleDeactivateCloudSync"
      @add-cloud-project-member="handleAddCloudProjectMember"
      @remove-cloud-project-member="handleRemoveCloudProjectMember"
      @rename-cloud-project="handleRenameCloudProject"
      @start-realtime-session="handleStartRealtimeSession"
      @join-realtime-session="handleJoinRealtimeSession"
      @stop-realtime-session="handleStopRealtimeSession"
      @request-project-transfer="handleRequestProjectTransfer"
    />

    <!-- Ultra-Compact Minimal Footer -->
    <footer style="text-align: left; padding: 2px 0.75rem; font-size: 0.65rem; color: var(--text-muted); border-top: 1px solid var(--border-color); background: var(--bg-secondary); margin-top: auto; display: flex; align-items: center; justify-content: flex-start; flex-shrink: 0; min-height: 20px; height: 20px; box-sizing: border-box;">
      <span style="font-family: monospace; font-weight: 600; color: var(--text-muted); font-size: 0.65rem; display: inline-flex; align-items: center; gap: 4px;" title="Codi de compilació d'elips">
        <svg xmlns="http://www.w3.org/2000/svg" width="11" height="11" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M20.59 13.41l-7.17 7.17a2 2 0 0 1-2.83 0L2 12V2h10l8.59 8.59a2 2 0 0 1 0 2.82z"/><line x1="7" y1="7" x2="7.01" y2="7"/></svg>
        <span>{{ buildCode }}</span>
      </span>
    </footer>
  </div>
</template>

<style scoped>
.loading-screen {
  position: fixed;
  top: 0;
  left: 0;
  width: 100vw;
  height: 100vh;
  background: linear-gradient(135deg, #0f172a 0%, #1e293b 100%);
  display: flex;
  justify-content: center;
  align-items: center;
  z-index: 99999;
  font-family: system-ui, -apple-system, sans-serif;
  color: #f8fafc;
}

.error-modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  width: 100vw;
  height: 100vh;
  background: rgba(15, 23, 42, 0.8);
  backdrop-filter: blur(6px);
  display: flex;
  justify-content: center;
  align-items: center;
  z-index: 10000;
}

.conversion-error-card {
  background: var(--bg-card, #1e293b);
  border: 1px solid rgba(239, 68, 68, 0.4);
  border-radius: 16px;
  width: 90%;
  max-width: 680px;
  max-height: 85vh;
  box-shadow: 0 20px 50px rgba(0, 0, 0, 0.5);
  display: flex;
  flex-direction: column;
  overflow: hidden;
}

.conversion-error-header {
  background: rgba(239, 68, 68, 0.1);
  border-bottom: 1px solid rgba(239, 68, 68, 0.25);
  padding: 1rem 1.25rem;
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.error-header-title {
  display: flex;
  align-items: center;
  gap: 0.75rem;
}

.error-header-title h3 {
  margin: 0;
  font-size: 1.15rem;
  color: #ef4444;
  font-weight: 700;
}

.error-icon {
  font-size: 1.4rem;
}

.conversion-error-body {
  padding: 1.25rem;
  overflow-y: auto;
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.error-line-badge {
  background: rgba(245, 158, 11, 0.15);
  border: 1px solid rgba(245, 158, 11, 0.35);
  color: #f59e0b;
  padding: 0.5rem 0.85rem;
  border-radius: 8px;
  font-size: 0.88rem;
}

.error-message-box {
  background: rgba(239, 68, 68, 0.08);
  border: 1px solid rgba(239, 68, 68, 0.2);
  border-radius: 8px;
  padding: 0.85rem 1rem;
}

.error-message-text {
  margin: 0;
  font-size: 0.92rem;
  color: var(--text-color, #f8fafc);
  font-weight: 500;
  line-height: 1.5;
}

.error-traceback-section {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.traceback-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  font-size: 0.82rem;
  font-weight: 600;
  color: var(--text-muted, #94a3b8);
}

.copy-error-btn {
  padding: 3px 10px;
  font-size: 0.75rem;
  display: inline-flex;
  align-items: center;
  gap: 4px;
}

.traceback-content {
  background: #0f172a;
  color: #f8fafc;
  padding: 1rem;
  border-radius: 10px;
  max-height: 260px;
  overflow-y: auto;
  font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
  font-size: 0.78rem;
  line-height: 1.5;
  margin: 0;
  white-space: pre-wrap;
  word-break: break-word;
  border: 1px solid rgba(255, 255, 255, 0.08);
}

.conversion-error-footer {
  padding: 0.85rem 1.25rem;
  border-top: 1px solid var(--border-color, rgba(255, 255, 255, 0.1));
  display: flex;
  justify-content: flex-end;
  gap: 0.75rem;
  background: var(--bg-secondary, #0f172a);
}

.loading-card {
  background: rgba(30, 41, 59, 0.7);
  backdrop-filter: blur(16px);
  border: 1px solid rgba(255, 255, 255, 0.08);
  padding: 3rem;
  border-radius: 20px;
  width: 90%;
  max-width: 500px;
  text-align: center;
  box-shadow: 0 20px 40px rgba(0, 0, 0, 0.3);
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 1.5rem;
}

.loading-logo {
  width: 60px;
  height: 60px;
  background: linear-gradient(135deg, #3b82f6 0%, #1d4ed8 100%);
  border-radius: 14px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 1.75rem;
  font-weight: 800;
  color: white;
  box-shadow: 0 8px 16px rgba(59, 130, 246, 0.25);
  margin-bottom: 0.5rem;
}

.loading-title {
  font-size: 1.5rem;
  font-weight: 700;
  color: #ffffff;
  margin: 0;
}

.loading-subtitle {
  font-size: 0.875rem;
  color: #94a3b8;
  line-height: 1.6;
  margin: 0;
}

.loading-spinner-container {
  position: relative;
  width: 80px;
  height: 80px;
  margin: 1rem 0;
}

.loading-spinner {
  position: absolute;
  width: 100%;
  height: 100%;
  border: 4px solid rgba(59, 130, 246, 0.1);
  border-top: 4px solid #3b82f6;
  border-radius: 50%;
  animation: spin 1s linear infinite;
}

.loading-spinner-inner {
  position: absolute;
  top: 10px;
  left: 10px;
  width: 60px;
  height: 60px;
  border: 4px solid transparent;
  border-bottom: 4px solid #60a5fa;
  border-radius: 50%;
  animation: spin-reverse 1.5s linear infinite;
}

.loading-status-box {
  background: rgba(15, 23, 42, 0.6);
  border: 1px solid rgba(255, 255, 255, 0.05);
  padding: 0.75rem 1.25rem;
  border-radius: 10px;
  width: 100%;
  display: flex;
  align-items: center;
  gap: 0.75rem;
  box-sizing: border-box;
}

.status-dot {
  width: 8px;
  height: 8px;
  background-color: #3b82f6;
  border-radius: 50%;
  flex-shrink: 0;
  animation: pulse-dot 1.5s infinite ease-in-out;
}

.status-text {
  font-size: 0.8rem;
  font-family: monospace;
  color: #cbd5e1;
  text-align: left;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
  flex-grow: 1;
}

@keyframes spin {
  0% { transform: rotate(0deg); }
  100% { transform: rotate(360deg); }
}

@keyframes spin-reverse {
  0% { transform: rotate(360deg); }
  100% { transform: rotate(0deg); }
}

@keyframes pulse-dot {
  0%, 100% { transform: scale(0.8); opacity: 0.5; }
  50% { transform: scale(1.2); opacity: 1; }
}

.logs-drawer-overlay {
  position: fixed;
  top: 0;
  left: 0;
  width: 100vw;
  height: 100vh;
  background-color: rgba(0, 0, 0, 0.4);
  z-index: 1000;
  opacity: 0;
  pointer-events: none;
  transition: opacity 0.3s ease;
}

.logs-drawer-overlay.open {
  opacity: 1;
  pointer-events: auto;
}

.logs-drawer-content {
  position: absolute;
  top: 0;
  right: -520px;
  width: 500px;
  max-width: 90%;
  height: 100%;
  background-color: var(--bg-card);
  box-shadow: var(--shadow-lg);
  display: flex;
  flex-direction: column;
  transition: right 0.3s cubic-bezier(0.16, 1, 0.3, 1);
  border-left: 1px solid var(--border-color);
}

.logs-drawer-overlay.open .logs-drawer-content {
  right: 0;
}

.logs-drawer-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 1rem 1.5rem;
  border-bottom: 1px solid var(--border-color);
  flex-shrink: 0;
}

.logs-drawer-body {
  flex: 1;
  overflow-y: auto;
  padding: 1.5rem;
  min-height: 0;
}

.badge-dot {
  position: absolute;
  top: 4px;
  right: 4px;
  width: 8px;
  height: 8px;
  background-color: var(--color-warning);
  border-radius: 50%;
  border: 1.5px solid var(--bg-card);
}

.btn-active {
  background-color: var(--color-primary-light) !important;
  color: var(--color-primary) !important;
  border-color: var(--color-primary) !important;
}
</style>
