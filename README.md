package com.expensetracker;

import android.app.Activity;
import android.view.View;
import android.app.AlertDialog;
import android.content.Intent;
import android.graphics.Color;
import android.graphics.Typeface;
import android.os.Bundle;
import android.text.Editable;
import android.text.TextWatcher;
import android.view.Gravity;
import android.widget.*;
import java.util.*;

public class TransactionsActivity extends Activity {

    DB db;
    LinearLayout listContainer;
    EditText searchInput;
    String currentMonth = "", currentCategory = "All", currentType = "all";
    TextView totalView;

    static final String[] TYPES = {"All","Debit (Spent)","Credit (Received)"};
    static final String[] TYPE_VALS = {"all","debit","credit"};

    @Override protected void onCreate(Bundle s) {
        super.onCreate(s);
        db = new DB(this);
        currentMonth    = getIntent().getStringExtra("month") != null ? getIntent().getStringExtra("month") : "";
        currentCategory = getIntent().getStringExtra("category") != null ? getIntent().getStringExtra("category") : "All";
        buildUI();
        loadData();
    }

    void buildUI() {
        LinearLayout root = new LinearLayout(this);
        root.setOrientation(LinearLayout.VERTICAL);
        root.setBackgroundColor(0xFFF4F6FA);
        setContentView(root);

        // Toolbar
        LinearLayout toolbar = new LinearLayout(this);
        toolbar.setOrientation(LinearLayout.HORIZONTAL);
        toolbar.setBackgroundColor(0xFF378ADD);
        toolbar.setPadding(dp(12),0,dp(12),0);
        toolbar.setGravity(Gravity.CENTER_VERTICAL);
        LinearLayout.LayoutParams tbLp = new LinearLayout.LayoutParams(-1,dp(54));
        toolbar.setLayoutParams(tbLp);
        Button back = new Button(this); back.setText("←"); back.setTextColor(0xFFFFFFFF);
        back.setBackgroundColor(0xFF378ADD); back.setTextSize(18);
        back.setPadding(dp(4),0,dp(8),0);
        back.setOnClickListener(new android.view.View.OnClickListener(){public void onClick(android.view.View v){finish();}});
        toolbar.addView(back);
        TextView title = tv("Transactions", 17, 0xFFFFFFFF, true);
        title.setLayoutParams(new LinearLayout.LayoutParams(0,-2,1));
        toolbar.addView(title);
        Button expBtn = new Button(this); expBtn.setText("↑ Export");
        expBtn.setTextColor(0xFF378ADD); expBtn.setBackgroundColor(0xFFFFFFFF);
        expBtn.setTextSize(13); expBtn.setPadding(dp(12),dp(4),dp(12),dp(4));
        expBtn.setOnClickListener(new android.view.View.OnClickListener(){public void onClick(android.view.View v){doExport();}});
        toolbar.addView(expBtn);
        root.addView(toolbar);

        // Search bar
        LinearLayout searchRow = new LinearLayout(this);
        searchRow.setOrientation(LinearLayout.HORIZONTAL);
        searchRow.setBackgroundColor(0xFFFFFFFF);
        searchRow.setPadding(dp(12),dp(8),dp(12),dp(8));
        searchRow.setLayoutParams(new LinearLayout.LayoutParams(-1,-2));
        searchInput = new EditText(this);
        searchInput.setHint("Search merchant, bank, category…");
        searchInput.setTextSize(14);
        searchInput.setBackgroundColor(0xFFF4F6FA);
        searchInput.setPadding(dp(12),dp(8),dp(12),dp(8));
        searchInput.setLayoutParams(new LinearLayout.LayoutParams(-1,dp(40)));
        searchInput.addTextChangedListener(new TextWatcher() {
            public void afterTextChanged(Editable e) { loadData(); }
            public void beforeTextChanged(CharSequence s,int a,int b,int c) {}
            public void onTextChanged(CharSequence s,int a,int b,int c) {}
        });
        searchRow.addView(searchInput);
        root.addView(searchRow);

        // Filter buttons row
        LinearLayout filterRow = new LinearLayout(this);
        filterRow.setOrientation(LinearLayout.HORIZONTAL);
        filterRow.setBackgroundColor(0xFFFFFFFF);
        filterRow.setPadding(dp(12),dp(4),dp(12),dp(8));
        filterRow.setLayoutParams(new LinearLayout.LayoutParams(-1,-2));

        // Month button
        Button monthBtn = filterChipBtn("Month: " + (currentMonth.isEmpty() ? "All" : monthLabel(currentMonth)));
        monthBtn.setOnClickListener(new android.view.View.OnClickListener(){public void onClick(android.view.View v){showMonthPicker(monthBtn);}});
        filterRow.addView(monthBtn);
        filterRow.addView(spaceView(8));

        // Category button
        Button catBtn = filterChipBtn("Cat: " + currentCategory);
        catBtn.setOnClickListener(new android.view.View.OnClickListener(){public void onClick(android.view.View v){showCategoryPicker(catBtn);}});
        filterRow.addView(catBtn);
        filterRow.addView(spaceView(8));

        // Type button
        Button typeBtn = filterChipBtn("Type: All");
        typeBtn.setOnClickListener(new android.view.View.OnClickListener(){public void onClick(android.view.View v){showTypePicker(typeBtn);}});
        filterRow.addView(typeBtn);
        root.addView(filterRow);

        // Totals row
        LinearLayout totalRow = new LinearLayout(this);
        totalRow.setOrientation(LinearLayout.HORIZONTAL);
        totalRow.setBackgroundColor(0xFFF4F6FA);
        totalRow.setPadding(dp(12),dp(4),dp(12),dp(4));
        totalRow.setLayoutParams(new LinearLayout.LayoutParams(-1,-2));
        totalView = tv("", 12, 0xFF888888, false);
        totalRow.addView(totalView);
        root.addView(totalRow);

        // List container in scroll
        ScrollView scroll = new ScrollView(this);
        scroll.setLayoutParams(new LinearLayout.LayoutParams(-1,0,1));
        listContainer = new LinearLayout(this);
        listContainer.setOrientation(LinearLayout.VERTICAL);
        listContainer.setPadding(dp(10),dp(4),dp(10),dp(24));
        scroll.addView(listContainer);
        root.addView(scroll);
    }

    void loadData() {
        String search = searchInput != null ? searchInput.getText().toString().trim() : "";
        List<Map<String,Object>> txns = db.getTransactions(currentMonth, currentCategory, currentType, search, 500);
        listContainer.removeAllViews();

        double spent=0, received=0;
        for (Map<String,Object> t : txns) {
            double amt = (double)t.getOrDefault("amount",0.0);
            if ("debit".equals(t.get("type"))) spent += amt;
            else received += amt;
        }
        if (totalView != null) {
            totalView.setText(txns.size() + " transactions  ·  Spent: ₹"+fmtINR(spent)+"  ·  Received: ₹"+fmtINR(received));
        }

        if (txns.isEmpty()) {
            TextView empty = tv("No transactions found", 15, 0xFF888888, false);
            empty.setGravity(Gravity.CENTER); empty.setPadding(0,dp(48),0,0);
            empty.setLayoutParams(new LinearLayout.LayoutParams(-1,-2));
            listContainer.addView(empty);
            return;
        }

        for (Map<String,Object> t : txns) {
            listContainer.addView(buildTxnCard(t));
        }
    }

    View buildTxnCard(Map<String,Object> t) {
        int catIdx = catIndex((String)t.getOrDefault("category","Other"));
        int color  = catIdx >= 0 ? MainActivity.CAT_COLORS[catIdx] : 0xFF888888;
        String icon= catIdx >= 0 ? MainActivity.CAT_ICONS[catIdx]  : "📦";
        boolean cr = "credit".equals(t.get("type"));
        String id  = (String)t.get("id");

        LinearLayout card = new LinearLayout(this); card.setOrientation(LinearLayout.HORIZONTAL);
        card.setBackgroundColor(0xFFFFFFFF);
        card.setPadding(dp(12),dp(12),dp(12),dp(12));
        LinearLayout.LayoutParams lp = new LinearLayout.LayoutParams(-1,-2);
        lp.setMargins(0,0,0,dp(8)); card.setLayoutParams(lp);

        // Icon
        TextView iconV = tv(icon,18,0xFF1A1A1A,false);
        iconV.setWidth(dp(40)); iconV.setHeight(dp(40)); iconV.setGravity(Gravity.CENTER);
        iconV.setBackgroundColor(Color.argb(40, Color.red(color), Color.green(color), Color.blue(color)));
        card.addView(iconV);
        card.addView(spaceView(10));

        // Body
        LinearLayout body = new LinearLayout(this); body.setOrientation(LinearLayout.VERTICAL);
        body.setLayoutParams(new LinearLayout.LayoutParams(0,-2,1));
        body.addView(tv(String.valueOf(t.getOrDefault("merchant","?")), 14, 0xFF1A1A1A, true));
        // Category badge
        TextView badge = tv("  " + t.get("category") + "  ", 11, color, true);
        badge.setBackgroundColor(Color.argb(40, Color.red(color), Color.green(color), Color.blue(color)));
        body.addView(badge);
        body.addView(tv(t.get("bank") + " · " + t.get("date"), 11, 0xFF888888, false));
        if (t.get("balance") != null) {
            body.addView(tv("Bal: ₹" + fmtINR((double)t.get("balance")), 11, 0xFFBBBBBB, false));
        }
        card.addView(body);

        // Right
        LinearLayout right = new LinearLayout(this); right.setOrientation(LinearLayout.VERTICAL);
        right.setGravity(Gravity.END);
        String sign = cr ? "+" : "-";
        right.addView(tv(sign+"₹"+fmtINR((double)t.getOrDefault("amount",0.0)), 14, cr ? 0xFF27500A : 0xFFE24B4A, true));

        // Edit category button
        Button editBtn = new Button(this); editBtn.setText("✏");
        editBtn.setTextSize(12); editBtn.setTextColor(0xFF888888);
        editBtn.setBackgroundColor(0xFFF4F6FA);
        editBtn.setPadding(dp(6),dp(2),dp(6),dp(2));
        editBtn.setOnClickListener(new android.view.View.OnClickListener(){public void onClick(android.view.View v){showCategoryEditor(id,(String)t.getOrDefault("category","Other"));}});
        right.addView(editBtn);

        // Delete
        Button delBtn = new Button(this); delBtn.setText("✕");
        delBtn.setTextSize(11); delBtn.setTextColor(0xFFCCCCCC);
        delBtn.setBackgroundColor(0xFFFFFFFF); delBtn.setPadding(dp(6),dp(2),dp(6),dp(2));
        delBtn.setOnClickListener(new android.view.View.OnClickListener(){public void onClick(android.view.View v){new android.app.AlertDialog.Builder(TransactionsActivity.this).setTitle("Delete").setMessage("Delete this transaction?").setPositiveButton("Delete",new android.content.DialogInterface.OnClickListener(){public void onClick(android.content.DialogInterface d,int w){db.deleteTxn(id);loadData();}}).setNegativeButton("Cancel",null).show();}});
        right.addView(delBtn);
        card.addView(right);

        // Tap to see raw SMS
        card.setOnClickListener(new android.view.View.OnClickListener(){public void onClick(android.view.View v){String raw=String.valueOf(t.getOrDefault("rawSms",""));String upi=(String)t.get("upiRef");new android.app.AlertDialog.Builder(TransactionsActivity.this).setTitle(String.valueOf(t.get("merchant"))).setMessage("Raw SMS:

"+raw+(upi!=null?"

UPI Ref: "+upi:"")).setPositiveButton("OK",null).show();}});
        return card;
    }

    void showMonthPicker(Button btn) {
        List<String> months = db.getMonths();
        String[] items = new String[months.size()+1];
        items[0] = "All months";
        for (int i=0;i<months.size();i++) items[i+1] = monthLabel(months.get(i)) + " (" + months.get(i) + ")";
        new AlertDialog.Builder(this).setTitle("Select Month")
            .setItems(items,new android.content.DialogInterface.OnClickListener(){public void onClick(android.content.DialogInterface d,int which){currentMonth=which==0?"":months.get(which-1);btn.setText("Month: "+(currentMonth.isEmpty()?"All":monthLabel(currentMonth)));loadData();}}).show();
    }

    void showCategoryPicker(Button btn) {
        String[] items = new String[MainActivity.CATEGORIES.length+1];
        items[0] = "All";
        System.arraycopy(MainActivity.CATEGORIES, 0, items, 1, MainActivity.CATEGORIES.length);
        new AlertDialog.Builder(this).setTitle("Select Category")
            .setItems(items,new android.content.DialogInterface.OnClickListener(){public void onClick(android.content.DialogInterface d,int which){currentCategory=which==0?"All":MainActivity.CATEGORIES[which-1];btn.setText("Cat: "+currentCategory);loadData();}}).show();
    }

    void showTypePicker(Button btn) {
        new AlertDialog.Builder(this).setTitle("Transaction Type")
            .setItems(TYPES,new android.content.DialogInterface.OnClickListener(){public void onClick(android.content.DialogInterface d,int which){currentType=TYPE_VALS[which];btn.setText("Type: "+TYPES[which]);loadData();}}).show();
    }

    void showCategoryEditor(String id, String current) {
        String[] items = new String[MainActivity.CATEGORIES.length];
        for (int i=0;i<items.length;i++) items[i] = MainActivity.CAT_ICONS[i] + "  " + MainActivity.CATEGORIES[i];
        int currentIdx = catIndex(current);
        new AlertDialog.Builder(this).setTitle("Change Category")
            .setSingleChoiceItems(items, currentIdx, null)
            .setPositiveButton("Save",new android.content.DialogInterface.OnClickListener(){public void onClick(android.content.DialogInterface d,int w){android.widget.ListView lv=((android.app.AlertDialog)d).getListView();int checked=lv.getCheckedItemPosition();if(checked>=0){db.updateCategory(id,MainActivity.CATEGORIES[checked]);loadData();}}}).setNegativeButton("Cancel",null).show();
    }

    void doExport() {
        String search = searchInput != null ? searchInput.getText().toString().trim() : "";
        List<Map<String,Object>> txns = db.getTransactions(currentMonth, currentCategory, currentType, search, 9999);
        if (txns.isEmpty()) { Toast.makeText(this,"No data to export.",Toast.LENGTH_SHORT).show(); return; }
        // Build CSV inline
        StringBuilder sb = new StringBuilder("Date,Bank,Type,Amount (Rs),Merchant,Category,Balance (Rs),UPI Ref,Raw SMS\n");
        for (Map<String,Object> t : txns) {
            sb.append(t.get("date")).append(",").append(t.get("bank")).append(",")
              .append(t.get("type")).append(",").append(fmtINR((double)t.getOrDefault("amount",0.0))).append(",")
              .append(csvEsc(t.get("merchant"))).append(",").append(t.get("category")).append(",")
              .append(t.get("balance")!=null?fmtINR((double)t.get("balance")):"").append(",")
              .append(t.getOrDefault("upiRef","")).append(",")
              .append(csvEsc(String.valueOf(t.getOrDefault("rawSms","")).replace("\n"," "))).append("\n");
        }
        try {
            java.io.File dir  = new java.io.File(getExternalFilesDir(null), "exports"); dir.mkdirs();
            java.io.File file = new java.io.File(dir, "transactions_export.csv");
            try (java.io.FileWriter fw = new java.io.FileWriter(file)) { fw.write(sb.toString()); }
            android.net.Uri uri = android.net.Uri.fromFile(file);
            Intent intent = new Intent(Intent.ACTION_SEND);
            intent.setType("text/csv"); intent.putExtra(Intent.EXTRA_STREAM, uri);
            intent.addFlags(Intent.FLAG_GRANT_READ_URI_PERMISSION);
            startActivity(Intent.createChooser(intent, "Share CSV via…"));
        } catch (Exception e) { Toast.makeText(this,"Export failed: "+e.getMessage(),Toast.LENGTH_LONG).show(); }
    }

    // Helpers
    Button filterChipBtn(String text) {
        Button b = new Button(this); b.setText(text); b.setTextSize(11);
        b.setTextColor(0xFF378ADD); b.setBackgroundColor(0xFFE6F1FB);
        b.setPadding(dp(10),dp(3),dp(10),dp(3)); return b;
    }
    TextView tv(String t, float sp, int c, boolean bold) {
        TextView v = new TextView(this); v.setText(t); v.setTextSize(sp); v.setTextColor(c);
        if (bold) v.setTypeface(null,Typeface.BOLD); return v;
    }
    View spaceView(int dp) { View v=new View(this); v.setLayoutParams(new LinearLayout.LayoutParams(dp(dp),0)); return v; }
    int dp(int dp) { return Math.round(dp*getResources().getDisplayMetrics().density); }
    int catIndex(String cat) { for(int i=0;i<MainActivity.CATEGORIES.length;i++) if(MainActivity.CATEGORIES[i].equals(cat)) return i; return MainActivity.CATEGORIES.length-1; }
    String fmtINR(double v) { return String.format("%,.0f",v); }
    String monthLabel(String m) {
        try { String[] p=m.split("-"); java.util.Calendar c=java.util.Calendar.getInstance(); c.set(Integer.parseInt(p[0]),Integer.parseInt(p[1])-1,1);
            return new java.text.SimpleDateFormat("MMM yyyy",java.util.Locale.getDefault()).format(c.getTime()); } catch(Exception e){ return m; }
    }
    String csvEsc(Object v) {
        if(v==null)return""; String s=String.valueOf(v);
        if(s.contains(",")||s.contains("\"")||s.contains("\n")) return "\""+s.replace("\"","\"\""+"\"");
        return s;
    }
}
